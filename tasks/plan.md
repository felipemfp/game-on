# Implementation Plan: Game On

Spec: [docs/ideas/game-on.md](../docs/ideas/game-on.md). Tasks with acceptance criteria: [todo.md](todo.md).

## Overview

A one-window Windows app with one big button. It lists what will close, closes it on press, shows progress per app, then shuts down WSL. The read-only preview is built first, so the keep list is proven before anything can be closed.

## The window

```
 READY                      WORKING                    NEEDS YOU
+----------------------+   +----------------------+   +----------------------+
|                      |   |                      |   |                      |
|       ( GAME )       |   |       ( .... )       |   |       ( TRY  )       |
|       (  ON  )       |   |       (      )       |   |       (AGAIN )       |
|                      |   |                      |   |                      |
|        Ready         |   |      Closing...      |   |  1 app needs you     |
|  7 apps will close   |   |       4 of 7         |   |  DBeaver is still    |
|                      |   |                      |   |  open                |
|  Chrome              |   |  Chrome      closed  |   |  DBeaver  still open |
|  DBeaver             |   |  DBeaver    waiting  |   |  Chrome      closed  |
|  WSL                 |   |  WSL        pending  |   |  WSL         closed  |
+----------------------+   +----------------------+   +----------------------+
```

Two more states use the same layout:

- **Done:** "Game on. 7 closed, 5.2 GB freed." (example numbers)
- **Confirm:** "Claude Code is working in WSL." The button reads "Close anyway". Shown before anything closes.

## Architecture Decisions

- **PowerShell 5.1 with WPF.** Both ship with Windows, so there is nothing to install or compile. Checked on this PC: a XAML window loads. C# would look the same but needs a .NET SDK, which is not installed. Electron and Tauri are too heavy for one button.
- **Three parts.** `Select` decides what closes (pure function: process list and config in, list of targets out). `Close` acts and reports `{ name, state, detail }`. `Window` only draws those reports. The decision that could close the wrong app is therefore testable without closing anything.
- **Work runs off the UI thread**, in a runspace, so the window stays responsive while apps close.
- **Runs from the Windows disk** (`%LOCALAPPDATA%\GameOn`), never from `\\wsl$`. Running from there would depend on the WSL instance it shuts down.
- **Keep list matches by folder as well as name.** `C:\Riot Games` and Steam's library are kept whole, so a game that is already open is not closed.
- **Order: windowed apps, background apps, Docker Desktop, WSL.** Docker runs on WSL, so it must stop first.
- **"Busy" means a Claude Code transcript changed in the last 2 minutes.** Checking for a `claude` process is no use, since open but idle sessions have one too. Checked on this PC: it found the one active session out of 7 transcripts from the past day.
- **Containers do not trigger a warning.** Three were running when checked, at least two of them background helpers. A warning that shows every time gets ignored. The preview lists them instead.
- **Pester 5 for tests.** Windows ships 3.4, whose syntax is incompatible with current docs and CI runners.

## Task List

Details in [todo.md](todo.md).

| # | Task | Depends on | Size | Who |
|---|---|---|---|---|
| 1 | Print what would close | none | M | Claude |
| 2 | Show the preview in the window | 1 | M | Claude |
| | **Checkpoint A: is the list right?** | | | **Felipe** |
| 3 | Close windowed apps politely | 2 | M | Claude |
| 4 | Quit background apps fully | 3 | M | Claude, Felipe runs it |
| | **Checkpoint B: is it safe?** | | | **Felipe** |
| 5 | Close Claude and WSL, with the busy check | 4 | M | Claude, Felipe runs it |
| 6 | Install it with a shortcut and a log | 5 | M | Claude |
| | **Checkpoint C: two-week trial** | | | **Felipe** |

Claude stays on the keep list until task 5, because closing it before the busy check exists could kill a working session.

The tasks run in sequence. Each builds on the same small set of files, so splitting them across sessions would cost more than it saves.

## Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Closes something you needed | High | Preview ships before closing exists; unknown apps are never forced |
| Closes a running game | High | Keep list by folder; a test covers Riot and Steam paths |
| Kills a Claude session mid-task | High | Busy check runs before the first app closes. It can miss a session waiting on one long command, so test that case in task 5 |
| Testing kills the session building it | Medium | Tests use a throwaway window. Felipe runs real Claude, Docker and WSL shutdowns, after the work is pushed |
| An app hides in the tray when closed | Medium | Report it as "still running"; add it to the named list |
| An app running as admin ignores the close request | Low | Report it; do not ask for admin rights |
| The app itself uses RAM (89 MB in a minimal check) | Low | It can be closed after the run |

## Open Questions

- **Jackett:** it runs as a Windows service, so the button cannot stop it without admin rights. Recommended: switch the service to manual start once and start it when needed. Until then it keeps running.
