# Game On: Tasks

Plan and reasoning: [plan.md](plan.md). Tests are written before the code they cover.

"Tests pass" means `Invoke-Pester ./tests` in Windows PowerShell with Pester 5, from task 1 onwards.

## Task 1: Print what would close

**Description:** A read-only command that lists the apps Game On would close and why. Sets up the project, tests and CI along the way.

**Acceptance criteria:**
- [ ] Lists every app with an open window except the keep list, plus running named background apps, once per app
- [ ] Never lists Windows' own windows, Game On itself, or anything under the Riot and Steam folders
- [ ] An unreadable or missing config stops with a clear message and an empty list

**Verification:**
- [ ] Tests pass, using made-up process lists for each rule above
- [ ] CI runs the tests on a Windows runner and is green
- [ ] Manual check: output matches what is open on this PC

**Dependencies:** None

**Files likely touched:** `src/GameOn.psm1`, `src/config.json`, `tests/Select.Tests.ps1`, `.github/workflows/test.yml`, `README.md`

**Estimated scope:** Medium

## Task 2: Show the preview in the window

**Description:** The WARP-style window: big button, status line and app list, filled from task 1. The button is disabled, so this version cannot close anything.

**Acceptance criteria:**
- [ ] Shows the same apps as the command from task 1, and refreshes when the window regains focus
- [ ] All five states (ready, working, needs you, confirm, done) can be shown with sample data
- [ ] Usable by keyboard, and state is given in words, not only colour

**Verification:**
- [ ] Tests pass for the state-to-message mapping
- [ ] Manual check: screenshot of each state

**Dependencies:** Task 1

**Files likely touched:** `src/GameOn.ps1`, `src/Window.xaml`, `tests/Window.Tests.ps1`

**Estimated scope:** Medium

## Checkpoint A: is the list right?

- [ ] Felipe opens it on a normal workday, with work apps running
- [ ] Nothing on the list should have been kept, and nothing is missing
- [ ] Felipe is happy with how the window looks

## Task 3: Close windowed apps politely

**Description:** Enables the button for windowed apps. Each gets the same request as clicking X on all its windows, then time to finish. Claude stays on the keep list until task 5.

**Acceptance criteria:**
- [ ] Each row moves from pending to closed or still open while the window stays responsive
- [ ] An app that asks about unsaved work is left open and named in the status line
- [ ] Unknown apps are never forced; "Try again" retries only what is left

**Verification:**
- [ ] Tests pass against throwaway windows: one that closes, one that refuses, one with two windows
- [ ] Manual check: Notepad with unsaved text survives

**Dependencies:** Task 2

**Files likely touched:** `src/GameOn.psm1`, `src/GameOn.ps1`, `tests/Close.Tests.ps1`

**Estimated scope:** Medium

## Task 4: Quit background apps fully

**Description:** Handles the named apps that keep running without a window: Chrome, Jellyfin, PowerToys, and Docker Desktop through its own `docker desktop stop` command.

**Acceptance criteria:**
- [ ] After a run, none of the named apps has a process left
- [ ] Each is asked first; only those marked safe in the config are forced, after a timeout
- [ ] One app failing or timing out does not stop the rest

**Verification:**
- [ ] Tests pass for ask, wait, force and timeout, using a throwaway process
- [ ] Manual check, run by Felipe: each app alone, noting what was left running
- [ ] Manual check, run by Felipe: Chrome's tabs can be restored after closing

**Dependencies:** Task 3

**Files likely touched:** `src/GameOn.psm1`, `src/config.json`, `tests/Close.Tests.ps1`

**Estimated scope:** Medium

## Checkpoint B: is it safe?

- [ ] Several real runs with no lost work
- [ ] Every app marked safe to force was confirmed by Felipe

## Task 5: Close Claude and WSL, with the busy check

**Description:** Takes Claude off the keep list and adds WSL as the last step. Before anything closes, checks for a busy Claude Code session and asks for a second press if there is one.

**Acceptance criteria:**
- [ ] With a busy session, nothing closes until "Close anyway" is pressed
- [ ] Claude quits fully, and WSL shuts down only after Docker Desktop has stopped and does not start again by itself
- [ ] If WSL is not running, the check does not start it; if the check fails, it asks rather than assumes

**Verification:**
- [ ] Tests pass for busy, idle, not running and check failed, with a stand-in for `wsl.exe`
- [ ] Manual check, run by Felipe after pushing: WSL is still stopped one minute later
- [ ] Manual check: a session waiting on a command longer than 2 minutes. Record whether it is caught

**Dependencies:** Task 4

**Files likely touched:** `src/GameOn.psm1`, `src/GameOn.ps1`, `src/config.json`, `tests/Wsl.Tests.ps1`

**Estimated scope:** Medium

## Task 6: Install it with a shortcut and a log

**Description:** A script that copies the app to the Windows disk and creates a shortcut to pin. Adds the end summary and a log.

**Acceptance criteria:**
- [ ] The shortcut opens the window without leaving a console on screen, with WSL stopped
- [ ] The summary shows apps closed and RAM freed, measured before and after
- [ ] Each run adds one log line: time, closed, still open, RAM freed. Reinstalling keeps the config and log

**Verification:**
- [ ] Tests pass for the log line and for reinstalling over an edited config
- [ ] Manual check: install, pin, run, reinstall

**Dependencies:** Task 5

**Files likely touched:** `install.ps1`, `src/GameOn.psm1`, `src/GameOn.ps1`, `tests/Install.Tests.ps1`, `README.md`

**Estimated scope:** Medium

## Checkpoint C: two-week trial

- [ ] Two weeks of gaming with zero apps closed by hand
- [ ] Anything closed by hand is added to the config, and noted here
