---
name: codex-pet-limit-rings
description: Install, run, customize, package, or debug the Codex Pet Limit Rings macOS companion app for Codex pets. Use when the user asks for Codex pet usage-limit rings, a menu-bar toggle, launch-at-login packaging, live/cached Codex limit visualization, or open-source distribution of the rings overlay.
---

# Codex Pet Limit Rings

## Core Rule

Keep the Codex desktop app unpatched by default. Ship and modify the rings as a companion macOS app that reads local Codex state and exposes its own menu-bar icon. Only discuss direct Codex app menu patching as a brittle optional route, because it requires `app.asar` patching, Electron integrity updates, and re-signing after Codex updates.

The rings are pet-agnostic. Do not add pet-specific setup unless a user explicitly asks for a custom visual treatment; by default the overlay follows whatever Codex pet is currently active.

## Locate The Project

If this skill is bundled in the repository, the project root is two directories above this `SKILL.md`. Otherwise find or ask for a checkout containing:

```text
tools/codex-pet-limit-rings.swift
tools/install-limit-rings.sh
tools/run-limit-rings.sh
```

Use that checkout as the working directory. Read `AGENTS.md` first if it exists.

## Common Tasks

Install or enable the rings for a user:

```bash
tools/install-limit-rings.sh
```

The installer builds the app, installs it into `~/Applications`, and enables login launch by default via `~/Library/LaunchAgents/com.codex-pet.limit-rings.plist`. Users can toggle that same setting from the menu item labeled `ログイン時に起動`. Hover readout size is controlled from the menu submenu `文字サイズ` (`小` / `中` / `大` / `特大` / `最大`, default `大` = 2×); the choice is stored in UserDefaults as `CodexPetLimitRings.readoutTextScale`.

Run a development build without installing a login item:

```bash
tools/run-limit-rings.sh
```

Uninstall:

```bash
tools/uninstall-limit-rings.sh
```

Install this skill into local Codex:

```bash
tools/install-codex-skill.sh
```

Verify the live app:

```bash
pgrep -fl CodexPetLimitRings
launchctl print "gui/$(id -u)/com.codex-pet.limit-rings" >/dev/null
```

## Data Contract

The rings read:

- `~/.codex/auth.json` for a local ChatGPT access token, then `https://chatgpt.com/backend-api/wham/usage` for live usage data.
- `~/.codex/.codex-global-state.sqlite` (`settings` table, scope `global`) for `electron-avatar-overlay-open` and `electron-avatar-overlay-bounds`; older Codex builds used `~/.codex/.codex-global-state.json`, which is only a fallback now because current builds leave it stale. Current Codex may store only live `x`/`y` at the top level and keep mascot geometry under `byDisplayId` or `byResolution`.
- `~/.codex/config.toml` for `avatar-overlay-mascot-width-px`, so cached geometry can be scaled to the user's current pet size.
- `~/.codex/logs_2.sqlite` only as a legacy fallback to the newest `codex.rate_limits` event when live usage fails and that older event exists.

Display an outer blue weekly ring and, when the plan exposes one (e.g. Plus), an inner teal five-hour ring. Identify windows by duration (604800 seconds weekly, 18000 seconds five-hour), regardless of primary/secondary ordering. Do not decode additional limits or store/render Spark buckets. A window at 0% remaining is drawn as a full red-tinted track and labelled `上限到達`. Show each remaining percentage and reset date in JST in the menu and hover readout, with `Live` for direct usage and `Cached` for legacy fallback. Keep hover text scaling independent of ring radius (default text scale: 2×).

Pet wakeups and moves are driven by a filesystem watcher on `~/.codex/.codex-global-state.sqlite` (or the legacy JSON when the SQLite store is absent), with a slow fallback timer for missed events. Keep that event-driven path intact when changing frame-following behavior.

## Editing Workflow

When changing behavior or visuals:

1. Edit `tools/codex-pet-limit-rings.swift`.
2. Keep packaging scripts in `tools/` and update `docs/limit-rings.md` when the user-facing contract changes.
3. Run `bash tools/test-limit-rings.sh` for usage parsing/rendering changes, then:

```bash
bash -n tools/*.sh
swiftc tools/codex-pet-limit-rings.swift -o tmp/codex-pet-limit-rings -framework AppKit -lsqlite3
tmp/codex-pet-limit-rings --preview tmp/limit-rings-preview.png --size 164
```

4. Relaunch with `tools/run-limit-rings.sh` for development or `tools/install-limit-rings.sh` for the packaged login-item flow.

## Open-Source Hygiene

Keep the app privacy-preserving, source-buildable, and uninstallable. Do not commit local `tmp/` builds, logs, derived pet spritesheets, or user-specific Codex data. Preserve the MIT license and document any new local files or permissions in `docs/limit-rings.md`.
