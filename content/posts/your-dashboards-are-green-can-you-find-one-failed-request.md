---
title: "Your dashboards are green. Can you find one failed request?"
description: "A reproducible Flask 500 across Tempo, Loki and Prometheus—with a negative control and the missing log shipper exposed."
date: 2026-12-10T06:42:37+01:00
draft: false
categories: ["Build Notes"]
tags: ["observability", "opentelemetry", "grafana", "docker", "python"]
---

Getting Grafana to load is easy. Getting three telemetry backends to tell you about the **same failed request** is the part where observability stops being interior decoration.

I wanted a small test with an answer stronger than “the containers are healthy.” Send one intentional HTTP 500. Find its server span in Tempo. Find its error log in Loki. Check that Prometheus scraped the error counter. Then search for a different trace ID that never existed and make sure nothing matches.

That last step matters. A query returning something is not proof it filtered anything.

**Disclosure:** I maintain [Observability in a Box (OIB)](https://github.com/matijazezelj/oib). This demonstration and draft were prepared with an AI assistant. The commands ran against published **v1.5.0**, commit `b271411839f2687c257a6ff4bb9a708cfa97dbd8`, on a disposable local stack. This is a worked integration test, not an independent review or a performance comparison.

## 1. Ask a question the telemetry can actually answer

The practical problem is not finding another dashboard. It is distinguishing these failures:

- The application never created a span.
- It created a span but did not propagate its context into logs.
- The log contains a trace ID but never reaches Loki.
- Loki has the log, but Grafana's trace-to-log query looks in the wrong place.
- Prometheus is running but never discovers the application's metrics endpoint.

These are real integration boundaries. Public discussions include [Loki correlation fields not producing the expected link](https://github.com/grafana/grafana/issues/107830) and [requests for an OTLP/JSON stdout exporter](https://github.com/open-telemetry/opentelemetry-python/issues/4661). Those reports motivate testing the boundaries; this demonstration does **not** claim to reproduce or fix every reported issue.

The success condition here is deliberately narrow: one known request, one stored server span, one stored error log with the same trace **and span** IDs, and a scraped HTTP-500 counter. No distributed-service hop, no service map, no production incident invented for dramatic effect.

## 2. Start with a release, not whatever main became this morning

The reproducible assets accompanying this article use an unmodified release checkout:

```bash
git clone --branch v1.5.0 --depth 1 \
  https://github.com/matijazezelj/oib.git release
git -C release rev-parse HEAD
# Recorded: b271411839f2687c257a6ff4bb9a708cfa97dbd8
```

The test uses the release's Flask example and its Grafana, Loki, Prometheus, Tempo and telemetry Alloy configuration. The shipped restricted overlays remove Docker log collection and cAdvisor. I also omitted the metrics Alloy service: even with the restricted overlay, that service still mounts host `/proc` and `/sys`.

That gives seven containers, no privileged mode, no container-mounted Docker socket, and no host `/proc`, `/sys` or log-directory mounts. **This is an app-observability subset, not a successful full `make install` test.** Every published port is bound to loopback.

There is an important limitation to “isolated”: these are ordinary Docker containers sharing the host kernel and using normal Docker networking. This is not an adversarial sandbox or an egress-isolated network. An intentionally absent scrape target still exists in the release configuration; its name can fall through to the host's DNS. Use a disposable machine, not a sensitive shared network, for a stricter boundary.

For capture only, I enabled anonymous Grafana **Editor** on its loopback port. That is a local override, **not an OIB default or deployment recommendation**. There is no TLS or OTLP bearer authentication in this local test. Do not copy those choices onto a shared or publicly reachable host. It also does not solve Grafana's anonymous-Viewer permissions or dashboard-link feature requests.

The [reproduction download](/downloads/your-dashboards-are-green-can-you-find-one-failed-request/oib-correlation-demo.zip) contains `demo/README.md`, prerequisites, generated-environment setup and the phase runner. Extract it, enter the `oib-correlation` directory, follow the README setup first, then run:

```bash
./demo/run.sh all
```

The released source stayed clean. The only release-tree additions were generated, ignored environment and target-discovery files. No application patch was slipped in to make the demonstration work. The example uses a moving Python base tag and `>=` dependency constraints, so a pinned source checkout is not a bit-for-bit reproducible image build. The download records the image digests and Python package versions that actually resolved.

## 3. Give the failed request an identity before sending it

The release's Flask instrumentation accepts W3C trace context. Generate the identity on the client, not by guessing which recent trace belongs to your request:

```bash
TRACE_ID=$(openssl rand -hex 16)
PARENT_ID=$(openssl rand -hex 8)

curl --ipv4 --max-time 10 -sS \
  -H "traceparent: 00-${TRACE_ID}-${PARENT_ID}-01" \
  http://localhost:3002/api/error
```

The recorded request returned **500**. Its trace ID was:

```text
3d3ec22d3029eef60d72300073f476ad
```

Tempo stored one `GET /api/error` server span. Its span ID was `988ec662c7c2ad31`, and its parent ID matched the synthetic parent sent in the header.

That is better evidence than matching timestamps. The parent ID existed in our request header before the server created the span. Finding it in stored telemetry verifies context propagation across that boundary.

The parent span itself was never exported. A trace-search view may therefore report a missing root span. That is expected for this injected external parent, not evidence that we traced a complete distributed transaction.

![The actual stored error trace](/images/your-dashboards-are-green-can-you-find-one-failed-request/01-tempo-trace.png)

## 4. The log shipper did not magically appear

Here is the catch a tidy promotional demo would be tempted to skip: **the restricted stack does not automatically ingest this application's stdout logs.**

The Flask example emits structured JSON to stdout. The restricted logging overlay removes the Docker log collector. Starting Loki does not persuade those log lines to teleport into it. Apparently networking still expects someone to do the work.

I used an explicit host-side fixture:

```bash
python3 demo/fixtures/forward_logs.py \
  --container example-flask-app \
  --endpoint http://localhost:24318/v1/logs \
  --service-name example-flask-app \
  --max-lines 2000
```

It reads **only this demonstration's container** through the host Docker CLI, parses JSON events and posts OTLP/HTTP logs to the telemetry Alloy receiver. It preserves trace ID, span ID and resource `service.name`. The bridge is demonstration code, **not released OIB functionality**. Running the Docker CLI still requires host Docker authority; avoiding a container socket mount does not remove that authority from the person running the fixture.

After the POST, the path is the released configuration: Alloy receiver → processors → Loki OTLP exporter → Loki.

The initial forwarding pass read 25 lines: seven JSON events were forwarded, six with trace context. Eighteen plain-text lines were counted separately rather than silently converted into invented structured events. The fixture is a bounded batch bridge, not a reliable continuous log collector; repeated runs may resend records.

The matching Loki query was:

```logql
{service_name="example-flask-app"}
  | trace_id="3d3ec22d3029eef60d72300073f476ad"
```

It returned one `error_triggered` event. Both its trace ID and span ID matched Tempo's stored span.

![One error log with the same IDs](/images/your-dashboards-are-green-can-you-find-one-failed-request/02-correlated-error-log.png)

For your own application, the lesson is independent of OIB: decide whether logs leave through an OTLP exporter, a file collector or a container-log collector. Trace context in stdout is useful, but it is not transport.

## 5. Exercise the navigation, not just the databases

OIB's useful shortcut here is its released datasource provisioning. Tempo already points to Loki with a trace-to-log query that handles a trace ID in structured metadata **or** the line text.

I opened the stored span in Grafana and clicked **Related logs**. The resulting Loki split view returned the same error event. This tested the actual provisioned navigation, not merely a YAML file that looked reassuring.

![Related logs opened from the stored span; cropped below the useful trace and log view to omit incidental connection attributes](/images/your-dashboards-are-green-can-you-find-one-failed-request/06-trace-to-log-link.png)

That is the demonstrated advantage: a prewired, inspectable integration path and a shipped instrumented example reduce the configuration you need to assemble for a learning lab. It is **not** evidence that OIB is faster, safer or cheaper than another stack. I did not perform that comparison.

The general diagnostic order is still yours to keep: prove the backend data exists, prove the IDs agree, then test the UI link. Debugging all three at once is how an afternoon goes missing.

## 6. Metrics are supporting evidence, not a per-request join

The release's `make prometheus-targets` generated file-based discovery for the running example. Prometheus stored:

```promql
app_requests_total{endpoint="/api/error",status="500"}
```

The initial verified value was **1**. The later resource-sampling loop sent more error requests, so a subsequent verification read **788**. The screenshot deliberately uses the original time window, where the counter was still one.

![The counter in the original verification window](/images/your-dashboards-are-green-can-you-find-one-failed-request/04-error-counter.png)

Do not put the trace ID into a Prometheus label to force a join. This metric is an aggregate counter with endpoint/status labels, **not a trace-linked exemplar**. Exact per-request identity was proved between the request header, Tempo span and Loki log. The metric confirms that the error counter reached Prometheus; the verifier alone does not establish a before/after counter delta.

## 7. Make the control fail honestly

The unused trace ID was:

```text
c659a65468ab8c75df5252d0b90c629c
```

Tempo returned HTTP 200 with an empty trace object. Loki returned zero entries after processing six candidate lines. That matters: an empty result from a populated stream is a stronger control than an empty result from an empty installation.

![The unused ID returns no matching logs](/images/your-dashboards-are-green-can-you-find-one-failed-request/03-negative-control.png)

The verifier exits nonzero on missing positive telemetry or inconsistent IDs. During review, I also found a bug in **our fixture**: backend errors on negative queries could be treated as “empty.” That is not a negative control; that is the server falling over and receiving a participation trophy.

I added seven offline regression cases. Five failed before the fix; all seven passed afterward. The hardened verifier then passed again against the real running backends. Unknown or unavailable is not the same as zero matches.

Two earlier fixture mistakes also caused false failures: assuming Tempo's older response shape and comparing base64-encoded OTLP IDs with hex strings. Both were corrected. None required changing the published application.

## 8. What it cost, and what the numbers do not say

On one shared four-vCPU Linux VM, the recorded phases were:

- Image pulls: **52.91 seconds**, with the required tagged images absent beforehand. That does not prove every reusable image layer was absent.
- Flask example build: **23.39 seconds**.
- Compose startup commands: **4.87 seconds**.

Startup-command completion is **not** full readiness. The runner probed services sequentially; its original per-service numbers cannot be presented as a common “seconds since startup” timeline. These are single-run observations, not clean-machine installation benchmarks.

The last recorded container-memory readings sum to approximately **0.70 GiB**, using Docker's reported memory-usage figures. That is not host RSS or total VM memory, and it excludes image storage and host overhead. Raw per-container samples accompany the article.

I am not publishing a load-performance result. The revised sampling attempt ran traffic for 14 seconds, but its five sample timestamps span 18 seconds. The final sample cannot be assumed to overlap the workload. Calling the entire phase “under load” would overstate what we measured. Keep the samples as a footprint/debugging artifact, not a throughput or CPU-efficiency claim.

One target is deliberately **DOWN**: the excluded host-metrics Alloy service. Seven other targets were up when checked. I am not claiming the complete health suite passed.

![Target health, including the deliberately excluded scrape pool](/images/your-dashboards-are-green-can-you-find-one-failed-request/05-target-health.png)

## If you want to copy the method

You do not need OIB to use the important parts:

1. Inject a fresh trace ID before making a controlled request.
2. Query stored spans and logs directly, not just readiness endpoints.
3. Compare span IDs as well as trace IDs.
4. Check the actual log transport path; stdout is not an exporter.
5. Use a never-emitted ID as a negative control, and reject backend failures rather than calling them empty.
6. Treat aggregate metrics as aggregates unless you have actually verified exemplars.
7. Test the UI navigation after the data path works.
8. Record missing targets, local overrides and sampling defects alongside the successes.

OIB supplied the backend wiring and the example. The extra fixture made the restricted-mode log path explicit. The result is a reproducible integration check with limits you can inspect—not another screenshot of seven green containers pretending to be an observability strategy.

**Reproduction and evidence:** [download the runnable demo and selected actual results](/downloads/your-dashboards-are-green-can-you-find-one-failed-request/oib-correlation-demo.zip). It includes `demo/README.md`, the bridge/verifier/tests, original raw resource samples, stored-query verification and review corrections. The downloadable evidence is selected from the actual run; raw private custody records and unrelated host inventory are omitted. The split-view screenshot is cropped below the useful trace and log view to omit incidental connection attributes; no result values were changed.

The full demo ran on 9 December 2026. After verification and screenshots, its seven containers were stopped. The final runner adds collision/ownership guards and sampling-coupled traffic. Its syntax, mock safety cases and actual collision/cleanup-refusal paths passed; a second successful clean-host lifecycle and destructive cleanup have not been rerun. Original timings belong to the original run, not the revised runner.
