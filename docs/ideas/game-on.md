# Game On

## Problem Statement

How might we clear a work PC for gaming in one press, without losing work?

Today that means closing Chrome, Claude, Docker, Orca, Slack, Jellyfin, Jackett, KeePassXC, PowerToys and whatever else was open for work (DBeaver, Freelens, Logseq...), then shutting down WSL, all by hand.

## Recommended Direction

A small Windows window in the style of the Cloudflare WARP client: one big button and a short list of messages. Opening it shows what would close. Pressing the button closes it and shows each app as closed, pending or needing attention.

It is **one-way**. Nothing is reopened afterwards; apps are opened again when they are needed.

It closes **everything with an open window except a keep list**, because the set of work apps changes too often for a fixed list. Closing is polite: an app that asks about unsaved work stays open and is reported. Only named background apps marked as safe are ever forced. WSL shuts down last.

It works for any game. It does not launch or detect them.

## Success

Two weeks of gaming with **zero apps closed by hand**, checked against the app's log. Higher FPS is not the goal and is not promised.

## Key Assumptions to Validate

- [ ] The keep list stays short. Test: open the window on normal workdays and read the preview, before closing is built.
- [ ] Chrome, Claude, Docker, Jellyfin and PowerToys each quit fully. Test: close each one alone and check that no process is left.
- [ ] A Claude Code session can be recognised as busy, not just open. Test: compare the warning with what sessions are really doing for a week.

## MVP Scope

- One window: big button, status line, list of apps with their state
- Preview on open, which changes nothing
- Polite close for every windowed app outside the keep list
- Named background apps: Chrome, Claude, Docker Desktop, Jellyfin, PowerToys
- WSL shutdown, with a second press required if a Claude Code session is busy
- Summary with RAM freed, and a log line per run

## Not Doing (and Why)

- **Reopening apps**: they are opened as needed.
- **Launching or detecting games**: it should work with any game.
- **Touching Riot, Vanguard, Steam or Discord**: games and voice chat may need them.
- **Force-closing unknown apps**: this is how unsaved work gets lost.
- **Stopping Windows services, including Jackett's**: needs admin rights on every run.
- **Changing Cloudflare WARP**: in DNS-only mode it does not carry game traffic.
- **Registry tweaks and "RAM cleaning"**: hard to undo, doubtful gain.
- **Settings screen or tray icon**: one user, one config file.

## Open Questions

- Jackett runs as a Windows service. Should it be switched to manual start, once, outside this app?
