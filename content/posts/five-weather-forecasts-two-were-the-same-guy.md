---
title: "I Asked Five Weather Forecasts. Two of Them Were the Same Guy."
description: "A one-day weather page taught me that five sources aren't five opinions, zero humidity means a broken sensor, and fog forecasts miss towns."
date: 2026-12-19T13:29:00+01:00
draft: false
categories: ["Build Notes"]
tags: ["Weather", "Python", "Forecasting", "Monitoring", "Homelab", "Data Quality"]
---

I wanted one thing: open a page, see whether it's going to rain tomorrow, and stop opening four apps that each disagree with each other in a confident voice.

So I built a weather page. Of course I did. A normal person would pick an app and live with it. I picked five forecast sources, a national met service, a volunteer station network, an air-quality model and two years of reanalysis history, and then I put a median on top of it like that makes it science.

The page is public at [weather.zezelj.org](https://weather.zezelj.org). The Git history shows thirteen commits between the first one and version 1.7.2, a little under twenty-four hours apart. I'm not going to pretend that number measures human effort; my agent wrote most of the code and I wrote most of the complaints. What it does measure is how fast a "simple weather page" turns into a list of things I had wrong about weather data.

Here's that list.

## Regret 1: five sources is not five opinions

The sources are Croatia's national met service (DHMZ, which publishes free XML forecasts for 323 places), Norway's yr.no, and three global models through Open-Meteo: ECMWF, Germany's ICON and the American GFS. The headline numbers are the **median**, not the mean, so one model having a bad day can't drag the answer.

Lovely. Democratic. Then the first build turned up a problem: from about day four, DHMZ and yr.no publish the *same* temperatures. Both use ECMWF's high-resolution model at that range. So "five sources agree" sometimes means "three sources agree, and one of them brought its cousin and they're both wearing name tags."

The fix was blunt: if two sources report identical daily max/min pairs, the consensus counts them once and the page says so. I checked today's data while writing this. On the row for six days out, DHMZ and yr.no both say 6.0 °C high, 1.0 °C low, and the page marks them as shared. On days four and five their highs match exactly but the lows don't, so the old wiki line saying they're "identical to 0.1°" is stronger than what today's payload shows. My guess, and it is only a guess, is that the two services cut the day into different windows. I haven't proven it.

And then, of course, the twist. On tomorrow's row the dedup rule flagged **yr.no and ICON** as twins, because both happened to say 14.3 high and 8.1 low. ICON is a German model. It has no reason to be yr.no's cousin; this almost certainly is a coincidence, and the rule as written can't tell a coincidence from a shared source. The damage is a tenth of a degree on the consensus high and two tenths on the low. Small. But the rule's job is to detect *provenance* and it's actually detecting *equal numbers*. Those are different things, and the triage note already listed it as a gap before I tripped over a live example. Equal is not the same as identical, which is something I've been saying about people for years.

## Regret 2: rain has a timestamp, and DHMZ reads it backwards

Every source gives hourly precipitation with a timestamp. Every source except one means "the rain in the hour *starting* at this time." DHMZ's `oborina` field means the hour *ending* at this time.

Plot them on one chart naively and DHMZ's rain bars sit one hour out of line with everyone else, which looks exactly like a forecast disagreement and is actually a filing difference. The adapter shifts it. Conventions are boring right up until they invent a disagreement.

## Regret 3: zero percent humidity is not a weather condition

The "now" card uses the nearest DHMZ automatic station: temperature, wind, pressure, humidity. For my town, the station's humidity is **always 0**.

Zero percent relative humidity in a Croatian December. That's not weather, that's the surface of Mars. The sensor is either missing or broken, and the feed reports it as a perfectly valid number instead of "I don't know." The adapter now treats 0 as missing, and the card takes measured humidity from nearby volunteer stations instead of the model.

This is the same lesson as my [watchdog that restarted the NVR 141 times](/posts/my-watchdog-restarted-my-nvr-141-times/), just wearing a raincoat: a value being present is not the same as a value being true.

## Regret 4: the models said fog. The town said no.

Feedback arrived the next morning: the page said fog, and there was fog east and west of town but not *in* town. Annoying, because the page was faithfully showing what yr.no and ICON were forecasting.

The models were doing what models do: showing fog wherever the conditions allow it on their grid. That morning a volunteer network had seven stations around town reporting 87–93% humidity with some wind. That isn't fog. One station about 7 km east was at 99% in light wind. That is fog. So the forecast wasn't wrong about the region. It was wrong about the place I actually live, which is the only place I care about.

Version 1.5.0 added a check against measurements: live stations within 10 km (15 km where they're sparse), at a similar altitude, not stale, not low-quality. If the model says fog but the median measured humidity is under 95% and most stations don't look foggy, the icon drops to a cloud-cover symbol and the card says, in so many words, "the models report fog, the measurements don't confirm it." Foggy stations nearby get listed. A day later, 1.6.0 added the other direction: two or more foggy stations in town switch the condition *to* fog even if the model says clear.

Notice the thresholds: 95%, 97%, 2.5 m/s, 800 m, two stations. Judgement calls written into code, not physics. They have one evening of "this looks right" behind them and tests proving the rule does what it says, not that it's correct. I'll know after a winter of mornings.

## Regret 5: the warnings that had already ended

Official weather warnings come as CAP feeds. A reviewer looking at the live site flagged expired warnings on the page. The cause: the feed keeps today's already-ended warnings until it's reissued, and the page trusted the feed.

1.5.1 dropped expired warnings. 1.7.0 did it properly: each warning is *active*, *upcoming* (shown with its start time) or *expired* (hidden); cancellations, test messages and all-clears are ignored; and if a warning's time is missing or can't be parsed, it is **never** hidden. That last one matters more than the rest. A weather page that hides a real warning because of a date-parsing bug is worse than one that shows a stale warning. Fail toward the scary one.

Those rules have unit tests, including UTC midnight boundaries. I ran the suite for this post: 15 tests, all passing. That proves the logic, not that DHMZ won't invent a new timestamp format next month.

## Regret 6: the metrics page I made public on purpose

The public instance runs on a small VPS behind Cloudflare, with the origin accepting traffic only from Cloudflare. In version 1.3.0, I made `/metrics` public on purpose, aggregate only: upstream timings, request timings, visitor counts per window, no IPs or place names, with a test rig that scans the output for anything that looks personal.

A reviewer said restrict it. My first instinct was the usual "but it's only aggregates." Then I thought about it for more than four seconds. Aggregate visitor counts and upstream timing are still reconnaissance: when the box is busy, which upstream is slow, how close the search rate limit is. None of that helps a visitor see the weather. In 1.7.0 it went behind a bearer token, scraped by my Prometheus, and the public endpoint answers 404 without it. I checked that again today: still 404.

The flip side, in the interest of not pretending I'm a privacy saint: the public instance logs each place view with IP and user agent for 90 days, and the page footer says so. A reviewer suggested rotating pseudonyms instead. I kept raw IPs. That's a deliberate decision, written down, not an oversight; you're allowed to think it's the wrong one.

## Regret 7: the bug I deployed that wasn't even in my change

This is the one that actually belongs on this blog.

The 1.7.0 release needed a new Prometheus scrape job and alert rules, so the deploy copied the Prometheus compose file to the Docker host. That file already had an **uncommitted** change sitting in my working tree from some earlier piece of work: the Prometheus image pin changed from `latest` to `v3.15.1`, never committed, never shipped. The notes don't say who made it, which in a one-man homelab narrows it down less than you'd hope.

The deploy copied the whole file. So "add a scrape job for the weather page" also upgraded the monitoring system to a new pinned version, and the commit swept up the change too. Nobody asked for that. Nobody reviewed it.

It came up healthy: scraping, rules loading, no errors. But the old image had already been pruned from the host, so **I can't tell you which version it replaced.** The outcome was fine and the evidence of what changed is gone, so "fine" is all I get to say.

I kept `v3.15.1`: the pin was evidently queued up anyway, and rolling an old Prometheus back onto newer data is the riskier move. The lesson went into the agent's runbook: run `git diff` on any shared file before copying it anywhere. "I only changed one line" means nothing when the file had two.

## Smaller regrets, in a bin

- **German chart labels were `NaN` for five releases.** The hour labels parsed a localised time string. German printed "NaN" under the chart from 1.4.0 until 1.7.0 fixed the parsing. Nobody told me. I'd like to think that's because nobody German was looking, not because they were too polite.
- **Place search ranks oddly.** The geocoder put a Czech hamlet called Čakov above Čakovec, and Kraków above the island of Krk. Results are now re-ranked by population, with a boost for Croatian places and exact name matches.

## What I don't know yet

- **Which source is actually best here.** There's a "who's right?" board that scores yesterday's forecasts against the station. As of today it has **one day** of scored data. One day says nothing. Ask me in a few months.
- **Whether the fog thresholds are right.** One evening of looking right plus unit tests isn't validation.
- **Whether the median beats any single model.** A weighted consensus is on the list, gated on months of stored forecasts. It has to beat the plain median out of sample, or it doesn't ship.
- **Whether the dedup rule should exist in its current form.** It catches the DHMZ/yr.no overlap and today it also caught a coincidence. Matching by provenance instead of equality is the obvious fix; I haven't written it.

## If you want to copy it

1. **Find out what your sources share before you average them.** Two services re-publishing the same model are one vote. Check where the numbers come from, not just whether they differ.
2. **Read the timestamp convention for every field.** "Rain at 14:00" means different things to different providers.
3. **Treat impossible values as missing.** Zero humidity, zero pressure, a temperature that hasn't changed in three days. A sensor that's broken often reports a confident number.
4. **Check models against measurements where you can.** A model grid cell is not your street. Nearby stations, even volunteer ones, will tell you when the forecast is describing the neighbours.
5. **When a parser fails, fail toward the warning.** Never hide an alert because you couldn't read its date.
6. **Aggregate metrics are still reconnaissance.** If a visitor doesn't need it, put it behind auth.
7. **`git diff` the whole file before you ship the file.** Your change may be one line. The file may have opinions of its own.

Same theme as [the night nothing was red and three things were dead](/posts/nothing-was-red-and-three-things-were-dead/): the data was there, it was just quietly lying. I built a page to stop four apps arguing with me. Now five sources argue with each other and I get to referee. Progress.
