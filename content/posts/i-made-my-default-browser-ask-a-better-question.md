---
title: "I Made My Default Browser Ask a Better Question"
description: "Browser Picker routes links to a browser and profile by rule, or asks under the cursor. One config for macOS and Linux; no magic, no telemetry."
date: 2026-12-13T09:43:00+01:00
draft: false
categories: ["Build Notes"]
tags: ["Browser Picker", "macOS", "Linux", "Swift", "Privacy", "Open Source"]
---

A link from a terminal, a chat app, or an email arrives with one instruction: open this. My operating system has one answer: send it to the default browser. Work login, personal reading, a throwaway link someone pasted into a chat — all of it goes to the same place unless I stop what I'm doing and copy the URL somewhere else.

Setting a different default browser doesn't fix that. It just changes which browser gets *all* the links. Very clever. I've moved the queue from one door to another and called it a routing policy.

So I built [Browser Picker](https://github.com/matijazezelj/browser-picker): a small default-browser replacement that doesn't render web pages. It takes an incoming link, applies my rules, and opens it in the browser **and profile** I actually want. If no rule matches, I pick from a menu. That's the whole pitch; I don't need a subscription, a cloud account, or an AI model to decide whether a work link belongs in a work browser.

This is a walkthrough of [the 0.4.0 source and release](https://github.com/matijazezelj/browser-picker/tree/507a4f8c03c7074891f100d112086a2776bf3148), not a claim that I've validated every browser on every desktop. For this article I read the config, routing and launcher code and the tests; downloaded the Linux x86_64 release, verified its SHA-256, and ran its `--version` and `--check` commands with a synthetic config. The release's CI passed its macOS, Linux x86_64 and Linux arm64 jobs. I did **not** run the macOS app or exercise a real desktop menu during this review. A green CI job is not a hand clicking a Safari profile.

## The useful bit: choose the *profile*, not just the app

Browser Picker is set as the default browser. A link from another app lands there first. On macOS, a menu appears under the pointer with the available browsers, their profiles and, where supported, private-window choices. Pick with the mouse or a key. The last non-private choice can be preselected; a private window isn't silently turned into next time's default. Hold Option while opening a link to get the menu even when a rule would normally route it directly.

On Linux, there's a binary registered for `http` and `https` through a desktop file. The menu uses the dmenu protocol: fuzzel, wofi, rofi, bemenu, tofi, dmenu, or an explicit command. Wayland doesn't give arbitrary programs a global mouse position, so I don't pretend the Linux menu follows the cursor the way the macOS one does.

Most links need no menu at all. The configuration is a small TOML subset in `~/.config/browser-picker/config.toml` (or under `$XDG_CONFIG_HOME`), read again for every link:

```toml
[picker]
fallback = ["Safari", "Firefox"]

[[rule]]
hosts = ["example.com", "*.example.com"]
open = ["Safari:Work", "Google Chrome:Work"]

[[rule]]
urls = ['^https://github\.com/example-org/']
open = "Firefox:Work"
```

These domains and profile names are examples, not my employer's routing rules. A host rule checks the **host**, not a word buried in a query string. The first matching rule wins. The list tries the first target that exists on *this machine*, so the same file can prefer Safari:Work on a Mac and Chrome:Work on a Linux box. Run `--list` to see the exact names installed on yours. If a rule names a profile the machine doesn't have, the picker asks instead of silently opening in some other profile.

The `urls` rule is different: it searches the whole incoming link with a regular expression. Anchor it to the start as above. An unanchored `example-org` in a query string isn't proof that the link goes to that organisation. It's just text supplied by whoever made the link. Host rules are the safer default; URL rules are for cases where the path genuinely matters.

I tried the example against the released Linux binary in an isolated config directory. `--check https://docs.example.com/page` reported the host rule and `--check https://github.com/example-org/project` reported the URL rule. Both ended in `opens: picker`, because my test environment didn't have the named profiles; that's an honest outcome, not proof either browser launched. A link with `example.com` only in its query matched no host rule. `javascript:alert(1)` was rejected as not an HTTP(S) link. You can run `--check` before handing the app every link you click. I'd recommend it.

## What happens when the picker gets it wrong?

A default browser is a lousy place for a silent failure. Break a config file and you've broken **every link from every other app**, not just one tab.

The [router](https://github.com/matijazezelj/browser-picker/blob/507a4f8c03c7074891f100d112086a2776bf3148/Sources/Core/Router.swift) has an explicit fallback chain: try the configured target, then the fallback browser plainly, then on macOS Safari as a last resort. It will not hand a link back to Browser Picker and create a loop. A broken config produces a line-numbered error and uses the fallback. Cancelling the menu is the exception: cancel means don't open this link, on purpose. If nothing can open it, the user gets a notification rather than an impressive display of nothing.

That claim has boundaries. A process starting successfully does not guarantee a page loaded. Mac's plain-open path waits for the system's completion callback for up to ten seconds; after that, it assumes the open worked. A browser can still fail later. The fallback handles *observed launch failures*, not every failure in the internet's long and tedious career.

One detail I like: error notifications name the link's **host**, not the path and query. Password-reset URLs and magic-login links often carry credentials in those parts, and Notification Center keeps notifications around. A notification that announces your entire URL is a security incident wearing a friendly little banner. The source checks HTTP(S) links before routing and refuses other schemes and switch-shaped inputs before they ever reach a browser's command line.

This isn't a security sandbox. The chosen browser still opens the site, and that browser's own privacy and security model still matters. Browser Picker says it makes no network requests of its own; its documented job is reading local configuration and profile names, then handing a URL to a browser. On macOS, launching a profiled Chromium or Firefox window can put the URL briefly in process arguments. That's documented too. "No telemetry" is not the same as "no trace anywhere in the operating system."

## One config, two operating systems, two very different headaches

The shared routing, host parsing and config live in Swift's Foundation-only core. The macOS side handles Apple events, LaunchServices and the native-ish cursor menu. The Linux side discovers desktop entries and launches a browser from its `Exec` line without passing that line through a shell. There are release tarballs for Linux x86_64 and arm64 alongside the Apple Silicon Mac app.

The shared file is useful, but a cross-platform rule is only as good as the targets available locally. `open = ["Safari:Work", "Google Chrome:Work"]` is deliberately a *preference list*, not a promise that Safari exists on Linux. A missing target opens the menu. A `fallback` matters most when the menu itself is unavailable; on Linux that means you should actually configure a browser you have, not keep `Safari` from the Mac example and hope the penguin grew an Apple logo overnight.

I haven't verified Firefox-family profile launching against real installations on either OS. Safari's profile menu names are matched in English; a non-English Safari may fall back to window-title discovery, but opening a new named-profile window can fail. The macOS menu's keyboard handling also hasn't been verified on every setup. Those are [documented limitations](https://github.com/matijazezelj/browser-picker#known-limitations), not a secret list I'm saving for after the download.

## The bit I would fix before calling this polished

The [0.4.0 release](https://github.com/matijazezelj/browser-picker/releases/tag/v0.4.0) is built and tested, with SHA-256 files for the downloads. But the Mac app is **ad-hoc signed, not notarized**. A browser-downloaded copy is quarantined by macOS, and you must deliberately open it or clear that quarantine flag after verifying the download. An ad-hoc signature changes on rebuild, so Accessibility permission may need to be granted again after an upgrade. I would rather say this up front than give you an install guide that ends with "why won't my Mac open it?"

There is a path for Developer ID signing and notarization in the release workflow, but this release did not take it. Don't confuse *the workflow can do it* with *the ZIP you downloaded has it*. Building from source with a stable local signing identity is another option; it takes more work, but keeps macOS grants across your own rebuilds.

The repo currently has no GitHub description, topics or homepage set. That's not a software bug, but for a tool asking strangers to make it their default browser, it is a rather committed attempt at being undiscoverable. I'll fix the shop window separately; it shouldn't be mistaken for an install requirement.

## If you want to try it

- Start at the [README and releases](https://github.com/matijazezelj/browser-picker). Mac requires macOS 14+; Linux has x86_64 and arm64 tarballs. Check the release checksum and read the signing note before opening a Mac download.
- Run `--list` to copy the browser and profile names *your* machine sees, then `--init-config` to get an example you can edit. `--init-config` doesn't overwrite an existing file.
- Make one boring host rule first. Use `--check` on a few links: the intended host, a subdomain, a link with the same word only in its query, and something that should not match. Remember `*.example.com` does **not** match `example.com`.
- Configure a fallback that actually exists on that OS. Test it by making one rule refer to a nonexistent profile, then fix the rule. Only after that, make Browser Picker your default.
- If a Safari or Firefox profile behaves strangely, [file an issue](https://github.com/matijazezelj/browser-picker/issues) with the OS, browser version, expected target and what opened instead. Please don't include a live password-reset link to illustrate it; a synthetic URL will do.

That's the tool: one little traffic cop standing in front of my browsers. It has no business deciding what I'm allowed to read. It just stops every link from going to the same room because the operating system knows exactly one answer.
