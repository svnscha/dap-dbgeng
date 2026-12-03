---
name: dap-backtest-loop
description: Use when back-testing dap-dbgeng features against real targets with scripted VS Code sessions - driving scenarios from dap-dbgeng-rc, recording DAP traces, reading them for bugs, and turning the good ones into replay fixtures. Covers what can run in parallel and what cannot.
---

# Back-testing features against real targets

The loop is: **script a scenario -> run it -> read the trace -> fix what it
exposes -> keep the trace as a fixture**. A feature is back-tested when a
recorded session proves it works against a real target and a replay test locks
that behavior in.

The harness is the `dap-dbgeng-rc` repository, checked out next to this one
(`uv run dap-dbgeng-rc run <scenario>`). Scenarios live in
`src/dapdbgeng_rc/scenarios/`.

## What can and cannot run in parallel

Live scenarios **cannot** run in parallel, and no amount of fanning out changes
it:

- one desktop: two windows fight over focus, and the Remote Control extension
  binds one port,
- one kernel target: KDNET accepts a single debugger,
- one service per machine: starting it twice is the same service.

Run live scenarios one at a time. What *does* parallelize is everything after
the trace exists: reading traces, cross-checking the request matrix, drafting
fixtures and tests. Fan out there.

## Running a scenario

The launch configuration must set `trace` (a path under `recordings/`), or the
run produces nothing to analyze:

```jsonc
"trace": "${workspaceFolder}/recordings/kernel.session.json"
```

The trace is written when the **adapter exits cleanly**, from the recorder's
destructor. A killed adapter leaves no trace - which is itself a finding, not a
harness glitch. Copy the file to a scenario-specific name straight after the
run; the next run overwrites it.

## Reading the trace, not the screen

A scenario that sleeps through a failed session looks exactly like one that
worked: steps print, the window looks plausible, nothing fails. **Judge a run by
its trace**, never by the step log.

```powershell
pwsh scripts/Format-DapSessionFlow.ps1 -Path recordings/<scenario>.session.json
```

Check: every request the scenario is about is present and `status=ok`; the stops
match what the scenario asked for; the session ends with `exited`/`terminated`
and a `disconnect` response. Screenshots are for what the *viewer* sees; the
trace is for what the *adapter* did. Both lie in different directions, so use
each for its own question.

## Turning a good run into a fixture

Only after the trace shows what the scenario claims:

```powershell
pwsh scripts/Normalize-DapRecording.ps1 recordings/<s>.session.json tests/replay/data/<s>.json
./build/windows-x64/tests/dap-dbgeng-tests.exe --gtest_filter=Replay.<Name> --gtest_repeat=5
npm run matrix   # the coverage page is generated from fixtures
```

A failing trace is evidence, not a fixture. Fix the adapter, re-record.

## Failure shapes to look for

- **A blocking engine wait with no way out.** Kernel `WaitForEvent` rejects a
  finite timeout with `E_NOTIMPL` (0x80004001), so a target that never answers
  holds the dispatcher thread. Unblock such waits with `SetInterrupt` (the one
  cross-thread-safe call) or by ending the session, not with a timeout argument.
- **Errors that lose their reason.** Every catch site reports the failure
  through `debugger_session_dispatcher::unwrap_failure_message`, never a bare
  "Failed to handle command: X".

## Choosing what to back-test

Pick targets from `docs/development/request-coverage.md`: requests that are
implemented but exercised by no fixture come first, then attach and launch
variants no recorded session covers.
