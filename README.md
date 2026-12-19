# Packets & Regrets

Public field notes from a SecOps engineer operating a home lab: architecture,
incident reports, security trade-offs, and verified repairs.

Public URL: <https://blog.zezelj.org>

## Published content

- [I Asked Five Weather Forecasts. Two of Them Were the Same Guy.](https://blog.zezelj.org/posts/five-weather-forecasts-two-were-the-same-guy/) — what a one-day multi-source weather page got wrong: shared models, rain timestamps, broken sensors, fog vs stations, expired warnings, and an unreviewed deploy
- [I Made My Default Browser Ask a Better Question](https://blog.zezelj.org/posts/i-made-my-default-browser-ask-a-better-question/) — Browser Picker's profile routing, failure handling, macOS/Linux differences, and honestly scoped release checks
- [Your dashboards are green. Can you find one failed request?](https://blog.zezelj.org/posts/your-dashboards-are-green-can-you-find-one-failed-request/) — a verified OIB v1.5.0 trace/log correlation exercise, negative control, actual screenshots and downloadable reproduction

- [My Coding Agent Has a Leash. Now It Leaves Receipts.](https://blog.zezelj.org/posts/my-coding-agent-now-leaves-receipts/) — HIB streaming pseudonymisation and decision logs, SIB's agent monitoring, and explicit tested-versus-deployed boundaries

- [The Lab](https://blog.zezelj.org/lab/) — public-safe architecture and operating model
- [What Actually Runs in the Home Lab](https://blog.zezelj.org/posts/what-runs-in-the-home-lab/)
- [Why the Lab Is Boring on Purpose](https://blog.zezelj.org/posts/why-the-lab-is-boring-on-purpose/)
- [The Website Was New. The CSS Was Four Months Old.](https://blog.zezelj.org/posts/the-website-was-new-the-css-was-four-months-old/) — immutable CDN caching and asset-byte verification
- [Prometheus on NFS: Healthy Until It Wasn't](https://blog.zezelj.org/posts/prometheus-on-nfs-healthy-until-it-wasnt/)
- [I Built the Cloud Audit SIEM I Kept Wishing Existed](https://blog.zezelj.org/posts/i-built-the-cloud-audit-siem-i-kept-wishing-existed/) — CAIB architecture, benchmarks, failure testing, and release-candidate boundaries
- [My Inventory Tool Filed a Complaint About Its Own Artwork](https://blog.zezelj.org/posts/my-inventory-tool-filed-a-complaint-about-its-own-artwork/) — source-of-truth inventory, honest "accurate" labels, and no invented data
- [I Gave My Network Gear a Voice. 99% of What It Said Was One Complaint.](https://blog.zezelj.org/posts/i-gave-my-network-gear-a-voice-and-it-would-not-stop-talking/) — UniFi syslog into [SIB](https://github.com/matijazezelj/sib), pipeline reconciliation, and separating proven noise
- [I Put One Docker App on Kubernetes. Download Was Fine. Upload Fell Off a Cliff.](https://blog.zezelj.org/posts/i-put-one-docker-app-on-kubernetes-download-was-fine-upload-fell-off-a-cliff/) — k3s + Cilium + Hubble flows into [SIB](https://github.com/matijazezelj/sib), four apps moved over, and a speed test that caught half a test
- [From 12,669 Findings to a To-Do List: Security Tooling for a Home Lab](https://blog.zezelj.org/posts/one-compose-command-seven-security-tools/)
- [My Coding Agent Has a Shell and My SSH Keys. So I Built It a Leash.](https://blog.zezelj.org/posts/my-coding-agent-has-a-shell-and-my-ssh-keys/)
- [Nothing Was Red, and Three Things Were Dead](https://blog.zezelj.org/posts/nothing-was-red-and-three-things-were-dead/)
- [My Watchdog Restarted My NVR 141 Times. It Was Guessing.](https://blog.zezelj.org/posts/my-watchdog-restarted-my-nvr-141-times/) — motion-only retention, unproven recovery actions, and an intervention counter without an alert

- [BSD, a Separate VLAN, and an Agent That Has to Show Its Work](https://blog.zezelj.org/posts/bsd-a-separate-vlan-and-an-agent-that-has-to-show-its-work/) — workload-driven BSD migrations, honest isolation boundaries, and evidence-bound issue approval/acceptance

- [I Stopped Being My Homelab's Sysadmin. Now I Manage One.](https://blog.zezelj.org/posts/i-stopped-being-my-homelabs-sysadmin-now-i-manage-one/) — delegated execution, retained judgment, evidence-bound acceptance, and no invented productivity multiplier

- [My Dashboards Showed 58 Things That Didn't Exist](https://blog.zezelj.org/posts/my-dashboards-showed-58-things-that-did-not-exist/) — absent versus unavailable entities, guarded dashboard cleanup, and a fresh ghost three days later

## Local development

Requires Hugo Extended 0.164.0 or newer.

```bash
hugo server --buildDrafts --disableFastRender
```

Open <http://127.0.0.1:1313>.

## Production build

```bash
hugo --gc --minify --printPathWarnings --printUnusedTemplates
```

The generated site is written to `public/`. Build output is intentionally not
committed.

## Deployment

Every push to `main` builds the site with Hugo 0.164.0 and deploys `public/`
as Cloudflare Workers static assets on `blog.zezelj.org`
(`.github/workflows/pages.yml`, configured by `wrangler.jsonc`). Pull requests
only run the validation build (`.github/workflows/validate.yml`).

A manual deployment, after `wrangler login`:

```bash
hugo --gc --minify
npx wrangler deploy
```

## Publication boundary

Before publishing, review every post for:

- credentials, tokens, cookies, hashes, and private keys;
- public IP addresses and externally reachable management endpoints;
- camera names, locations, or stream details;
- directly reusable internal network maps;
- active vulnerabilities that have not been remediated;
- employer/customer/internal-company details;
- claims not supported by captured evidence.

RFC1918 addresses are omitted by default even though they are not secrets. The
private operational wiki is never used as the public site source tree.

## Licensing

- Article and documentation content: CC BY 4.0
- Templates, CSS, and supporting code: MIT

See `LICENSE.md`.
