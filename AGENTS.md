# dap-dbgeng

A Windows [Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol/) server
backed by the Windows debug engine (`dbgeng` / `dbghelp`). DAP-speaking clients (e.g. VS Code)
drive native Windows debugging through it. C++20, CMake + Ninja, vcpkg manifest mode. The single
product is `dap-dbgeng.exe`, a console app that speaks DAP over stdin/stdout.

## Build / test / format

The Ninja build needs the MSVC toolchain on the environment. The npm scripts enter the VS
developer shell automatically (via `scripts/With-DevEnv.ps1`), so they work from any shell:

```powershell
npm run configure     # cmake --preset windows-x64 (Ninja, vcpkg from VCPKG_ROOT)
npm run build         # cmake --build --preset windows-debug
npm test              # ctest --preset windows-debug  (unit + integration + replay)
npm run generate      # regenerate src/protocol from the DAP schema
npm run matrix        # regenerate the request coverage page (docs/development/request-coverage.md)
npm run build:vsix    # Release adapter + bundle it into the extension + package the VSIX
pwsh scripts/Format.ps1   # clang-format changed files (git-aware)
```

The extension is TypeScript: `npm --prefix vscode run compile` type-checks and emits `vscode/out`
(what `main` points at, and what `vscode:prepublish` runs before packaging).

The request coverage matrix is generated, not hand-maintained: `npm run matrix` rewrites
`docs/development/request-coverage.md` from the dispatch, handlers, and replay fixtures, and CI runs
`npm run matrix:check` to fail if the committed page drifts. Regenerate and commit it after adding a
handler or a replay fixture.

Running `cmake`/`ctest` directly works too, but only from a VS developer environment (e.g. the
"x64 Native Tools" prompt) so `cl`/`link` are on PATH and `VCPKG_ROOT` points at the bundled vcpkg. Windows-only (dbgeng). vcpkg deps
(`vcpkg.json`): `fmt`, `nlohmann-json`, `spdlog`, `gtest`. vcpkg is pinned via `builtin-baseline`
in `vcpkg.json`; bump that commit deliberately to move dependency versions (the manifest lists no
per-package version constraints).

## Branches and releases

`develop` is the default branch and where work lands; branch from it (`feat/...`, `fix/...`,
`chore/...`) and target pull requests at it. `main` is fast-forwarded to the last released commit
and is never developed on.

The repository squash-merges, so the pull request title becomes the commit subject that
release-please reads: use Conventional Commits (`feat:`, `fix:`, `docs:`, `ci:`, `chore:`, `!` or
a `BREAKING CHANGE:` footer). release-please keeps a release pull request open against `develop`;
merging it bumps `package.json` / `vscode/package.json`, writes the generated `CHANGELOG.md`, tags
`vX.Y.Z`, advances `main`, and publishes the VSIX. Do not hand-edit `CHANGELOG.md` or the version
fields, and do not tag by hand. `vscode/CHANGELOG.md` stays hand-written.

## Targets

Shared production code lives in an internal CMake `OBJECT` library (`dap-dbgeng-objects`) that
produces no standalone artifact; both `dap-dbgeng.exe` and the test binary (`dap-dbgeng-tests`)
link the same objects. Add production sources to `src/CMakeLists.txt`, test sources to
`tests/CMakeLists.txt`.

```
src/
  stdafx.h        precompiled header (see "Precompiled header" below)
  main.cpp        entrypoint: logger init, binary stdio, transport.run(server)
  core/           threading primitives: channel, task_queue, event_sink
  protocol/       generated DAP types + dispatch (protocol.h, dap_service.h) - generated, do not edit
  transport/      stdio framing server, trace recorder, message-writer interface
  service/        dap_server + one dap_server_<command>.cpp per DAP request
  debugger/       debugger_session (dbgeng COM, native DbgEng APIs) - split by theme across files
  util/           argument reader, message inspector, session dispatcher/factory, command classifier
tests/            GoogleTest, following the src/ layout; tests/replay drives recorded sessions
test-targets/     native debuggees the tests launch/attach to (testapp), kernel driver (sys)
protgen/          Python generator that emits src/protocol from the DAP schema
scripts/          PowerShell helpers (build env, formatting, trace tooling)
vscode/           VS Code extension: manifest, TypeScript in src/, target-hook scripts in scripts/
```

The extension's `src/` splits by concern: `extension.ts` (activation and registration),
`adapter.ts` (adapter path + `--list-processes`), `processPicker.ts`, `targetConfig.ts` (the
launch config's `target` block), `hooks.ts` (running hook command lines), `lifecycle.ts` (binding
hooks to session moments), `commands.ts` (palette commands). `vscode/scripts/` holds the bundled,
standalone-usable PowerShell that hook commands call - see `docs/development/f5-experience.md`.

## Conventions

Path-scoped rules live in nested `AGENTS.md` files: `tests/AGENTS.md` (replay fixtures, the
matcher's thread-event tolerance, unoptimized debuggees), `src/protocol/AGENTS.md` (generated
code: change `protgen/protogen.py` and run `npm run generate`, never hand-edit `src/protocol/`),
and `docs/AGENTS.md` (user guide authoring).

### Precompiled header (the one convention to remember)

`src/stdafx.h` is force-included into **every** translation unit (via
`target_precompile_headers`). It is the **single include point** for the common dependencies:
`windows.h` (with `WIN32_LEAN_AND_MEAN` + `NOMINMAX`), `dbgeng.h` / `dbghelp.h`, the common STL,
and `fmt` / `nlohmann/json` / `spdlog`.

Therefore: **do not re-include those headers anywhere** - not in project headers, not in sources.
Project headers here are intentionally *not* self-contained; they assume the PCH.

- Need a **common** standard header that isn't in the PCH yet? Add it to `stdafx.h`, not to an
  individual file.
- Only include locally what the PCH genuinely does not carry: **project headers**
  (`"core/channel.h"`), **test-only** headers (`<gtest/gtest.h>`), and **target-specific** headers
  (e.g. `<spdlog/sinks/stdout_color_sinks.h>` in `main.cpp`).

The generated protocol library (`src/protocol/`) propagates its own PCH (`dap_service.h`, which
includes `protocol.h`) `PUBLIC` to everything that links it, so consumers neither `#include` the
protocol nor re-parse the large generated header per translation unit.

### C++ style

- **Formatting.** clang-format, Microsoft base, 4-space indent, 120 columns (`.clang-format`). Run
  `pwsh scripts/Format.ps1` (git-aware, changed files only) before committing; `npm run
  format:check` verifies without modifying. Line endings are LF (`.gitattributes`).
- **Warnings.** Our targets (`dap-dbgeng-objects`, `dap-dbgeng`, `dap-dbgeng-tests`) build at
  `/W4 /WX` - a new warning fails the build. The generated `src/protocol/` and third-party code are
  exempt (set on their own targets), so keep hand-written code warning-clean.
- Match the surrounding code's idiom and naming (`lower_case` for types/functions/variables,
  trailing `_` on private members) - see `.clang-tidy`.

### Markdown typography

Applies to every Markdown file in the repo (README, AGENTS.md, the docs guide, skills, target
READMEs).

- Use a plain hyphen `-`. Never use an em dash (U+2014, the long `-`) or an en
  dash (U+2013). Write ranges as "0 to 9" or with a hyphen, and break a clause
  with a comma, parentheses, or a new sentence instead of a dash.
- No emojis anywhere. The fix is wording, not deletion (for example write
  "Planned", not a construction-sign emoji), so they are reported, not stripped.

Run the formatter, which scans every `*.md` (skipping vendored/generated trees):

```powershell
pwsh scripts/Format-Docs.ps1            # fix dashes, report emoji
pwsh scripts/Format-Docs.ps1 -Check     # verify only (non-zero exit if not clean)
```

## Architecture notes (threading)

Applies to `src/service/`, `src/debugger/`, `src/core/`, `src/transport/` and `src/main.cpp`. The
design is shaped by **dbgeng thread-affinity**, not by throughput:

- The DAP transport runs on the **main thread** (reads stdin, dispatches requests). All debug
  engine work runs on one dedicated **dispatcher thread** that alone owns `IDebugClient` and
  receives engine callbacks; handlers reach it through `util::debugger_session_dispatcher::invoke`.
  Only `IDebugControl::SetInterrupt` (pause) is called cross-thread, off the dispatcher.
- Outbound order is total: every response and event is pushed onto a single FIFO
  `core::channel<nlohmann::json>` drained by one writer thread, so wire order is deterministic.
- A wait-for-session-event loop pumps `WaitForEvent` on the dispatcher; engine callbacks set a
  pending-stopped state and queue `stopped`/`thread`/`exited`/`terminated` events. The coordinator
  for this lives in `service/dap_server_session_events.cpp`.
- **stdout is the DAP transport** - never log to it. All logging goes to **stderr** (spdlog
  `stderr_color_mt`).
