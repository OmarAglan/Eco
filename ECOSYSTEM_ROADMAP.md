# Eco Integration Roadmap

This roadmap orders work that crosses repository boundaries. It does not replace
the project roadmaps and cannot be used to bypass their release or correctness
gates.

## Operating principles

1. **Contracts before coupling.** Consumers integrate only with documented,
   versioned producer surfaces.
2. **Hosted path first.** Qalam + Takween + Baa must work as one developer
   experience before freestanding integration expands.
3. **Text remains inspectable.** Baa-to-Nazm integration begins with Arabic
   textual assembly and a shadow comparison path.
4. **No silent fallback.** Unsupported compiler, assembler, target, package, or
   manifest behavior must fail visibly.
5. **Deterministic dependency state.** Future packages use a committed lockfile,
   hashes, and no implicit lifecycle scripts.
6. **PyramidOS gates remain authoritative.** No integration milestone may divert
   its own milestone plan (today the 0.0.1 boot, memory, process, IPC, native
   ABI, and first-window milestones).
7. **A shell is not a compiler dependency.** ArbSh is the official Arabic shell
   direction, but Baa, Nazm, and Takween remain directly invokable tools.
8. **Share contracts and corpora before runtime libraries.** Qalam, ArbSh,
   Pyramid-Engine, and PyramidOS use different languages and rendering stacks;
   common Arabic behavior begins as versioned data fixtures and acceptance
   tests rather than forced binary coupling.
9. **A receipt names a revision or it proves nothing.** `ecosystem.lock.json`
   records verification as `{ run_url, verified_revision, verified_at }` and
   accepts it only when the revision equals the pin. Where CI has never run
   against the pinned commit the receipt stays `null` and the open work is
   named in `pending_gates`. A local build is never recorded as a receipt.
10. **A pin may be frozen deliberately.** Drift is reported with its direction
   by `scripts/eco-status.ps1` and resolved by a recorded decision — never by
   silently re-pinning to whatever the workspace happens to hold.

## E0 — Contract reconciliation

**Outcome:** every repository agrees on ownership and current compatibility.

- [x] Add Nazm to Baa's ecosystem boundaries and compatibility matrix.
- [x] Replace Takween's Baa 0.4.4.1 baseline with an explicit migration baseline.
- [x] Record which Baa JSON/build contracts are implemented versus planned.
- [x] Define the Baa/Nazm producer-consumer boundary and shadow admission gate.
- [x] Record the PyramidOS i386 versus ecosystem x86-64 strategy decision as an
      explicit architecture gate. PyramidOS since moved to x86-64 (UEFI and
      Limine, C++20), which closes it; the i386 kernel stays on `legacy-i386`.
- [x] Add an umbrella lock snapshot and static consistency check.
- [x] Add one hosted smoke command covering Baa QA, Takween build/run, Qalam
      tooling tests, and optional Nazm verification.

**Gate:** `.\scripts\check-ecosystem.ps1` passes and no canonical ecosystem
document omits a participating project.

## E1 — Takween build-system foundation

**Outcome:** Takween is a tested, cross-platform consumer of current Baa
contracts rather than a Windows command-string wrapper.

- [x] Move the source baseline to Baa 0.6.0 and verify help/version/init/check/build/run/clean.
- [x] Add an automated CLI, clean-safety, build, and run smoke runner; focused
      parser unit separation remains part of the foundation gate.
- [x] Replace `cmd /c` process composition with a structured argv/cwd process
      API supplied by Baa.
- [x] Consume compiler exit codes, diagnostics JSON, and build manifests without
      parsing human output.
- [x] Consume Baa `target-info-v1` discovery instead of assuming a Windows executable.
- [x] Define `takween-manifest-v1`: typed values, sections, targets, profiles,
      dependencies, and workspaces; preserve a documented v0 migration path.

**Gate:** the same sample project builds and runs on Windows and Linux, and a
source error is available as `diagnostics-json-v1` to callers.

**CI receipt (2026-07-13):** Baa build/quick/full passed on Windows and Linux in
[run 29242072003](https://github.com/OmarAglan/Baa/actions/runs/29242072003);
the shared Takween smoke suite passed on `windows-latest` and `ubuntu-latest`
in [run 29251889635](https://github.com/OmarAglan/Takween/actions/runs/29251889635).

## E2 — Qalam hosted workflow

**Outcome:** Qalam provides fast language feedback through Baa and project
workflows through Takween.

- [x] Invoke `baa --check --diagnostics=json` for structured editor diagnostics.
- [x] Validate schema version and render file/span/code/message/hints.
- [x] Discover `مشروع.تكوين` and route build/run/clean/test through Takween.
- [x] Retain direct Baa compile as an explicit single-file fallback.
- [x] Add Qt tests for compiler argument construction, JSON parsing, and Takween
      project discovery/invocation.
- [x] Complete Qalam Workbench Phase A with separate recent projects/files,
      reopen/remove actions, autosaved crash recovery, and an interrupted-session
      restoration test through the real file manager.
- [x] Complete Workbench Phase B with one shared document model, at most two
      horizontal or vertical editor groups, tab drag/move actions, shared
      content/save/undo state, one bottom panel, and persisted/restored tabs,
      active documents, orientation, and splitter sizes.

**Gate:** opening a broken Takween project displays the correct structured Baa
diagnostic; fixing it allows build and run through Takween.

**Workbench receipt (2026-08-27):** Qalam 3.5.0 passed 28/28 local Windows
tests, including the recent-project, crash-recovery, shared-document, disk-save,
two-group, and split-session fixtures. Its isolated Qalam + Baa-LSP payload and
standalone installer built successfully. Baa Developer Kit 0.4.0 records and
packages that exact installer; clean all-users lifecycle and cross-platform CI
remain release gates.

### E2.1 — Baa language-server boundary

**Outcome:** Qalam consumes semantic editor services through a standard,
Baa-only LSP process instead of owning compiler analysis transport.

- [x] Define the Qalam ↔ Baa-LSP ↔ Baa ownership boundary.
- [x] Create the standalone Baa-LSP repository and initial protocol core.
- [x] Implement framing, lifecycle, full document synchronization, and the
      `diagnostics-json-v1` bridge with UTF-8 byte to UTF-16 conversion.
- [x] Connect Qalam's generic LSP client and retire its direct live compiler
      process after diagnostic parity.
- [x] Add compiler-backed symbols, completion, hover, signature help,
      definition, references, rename, code actions, formatting, semantic
      tokens, folding, and selection ranges through versioned Baa contracts.
- [x] Pass real-process, rapid-edit, Arabic-path, active-cancellation, Windows,
      and Linux integration gates with pinned Baa, Nazm, and Takween builds.
- [x] Recover unexpected Baa-LSP exits in Qalam with capped backoff, reopen the
      newest unsaved document versions, and stop after three failed restarts.
- [x] Package Baa-LSP independently and under Qalam's automatic discovery path
      on Windows/Linux; run the independent protocol client against the
      installed server and isolate the combined Windows runtime.
- [x] Add dynamic Takween workspace folders and refresh project context when
      `مشروع.تكوين` or `تكوين.قفل` changes, without parsing either file in Qalam.
- [x] Add compiler-owned parameter-name inlay hints through Baa's versioned
      `inlay-hints-json-v1`, strict Baa-LSP translation, and source-safe Qalam
      overlays without editor-side language inference.
- [x] Add telemetry-free structured server logs through the opt-in
      `baa-lsp-log-v1` contract and a bounded plain-text Qalam consumer.
- [x] Replace old-system `T*` Qalam-owned source/type names with explicit
      `Qalam*` names and enforce the boundary with a source naming test.

**Gate:** an unsaved Baa error travels Qalam → Baa-LSP → Baa and returns as a
version-matched LSP diagnostic on Windows and Linux, with no shadow file and no
compiler-output parsing inside Qalam.

**CI receipt (2026-08-11):** Baa-LSP built its pinned Baa, Nazm, and Takween
revisions and passed all eight protocol suites on `windows-latest` and
`ubuntu-latest` in
[run 31503770097](https://github.com/OmarAglan/Baa-LSP/actions/runs/31503770097).
That run closes the real-process protocol gate; the later receipts below close
client crash recovery and packaging.

**Packaging receipt (2026-08-11):** standalone Baa-LSP archives passed in
[run 31506691139](https://github.com/OmarAglan/Baa-LSP/actions/runs/31506691139),
then combined Qalam + Baa-LSP Windows/Linux artifacts passed in
[run 31506739091](https://github.com/OmarAglan/Qalam-IDE/actions/runs/31506739091).
Crash recovery and packaging are now closed.

**Dynamic workspace receipt (2026-08-11):** Baa-LSP add/reload/remove and
visible failed-refresh coverage passed against real Takween on both hosts in
[run 31509393734](https://github.com/OmarAglan/Baa-LSP/actions/runs/31509393734).
Qalam's Arabic multi-root client fixture and combined Windows/Linux packages
passed in
[run 31509433467](https://github.com/OmarAglan/Qalam-IDE/actions/runs/31509433467).
Structured logs remain production-admission work.

**Structured log admission progress (2026-10-10):** Baa-LSP `a0a39a2` freezes
the 16 `baa-lsp-log-v1` events in an installed catalogue, binds every server
log call site to it, and requires every event sent by the real server with
real Baa and Takween to be a catalogued one; Windows and Linux passed in
[run 38052093589](https://github.com/OmarAglan/Baa-LSP/actions/runs/38052093589).
The Eco full check now requires Qalam's Arabic presenter and the catalogue to
hold the same event set.

**Structured log admission closed (2026-10-10):** the catalogue, the call-site
contract, the real-server runtime check and the Qalam cross-check all passed:
Baa-LSP on Windows and Linux in
[run 38052093589](https://github.com/OmarAglan/Baa-LSP/actions/runs/38052093589),
the full Eco check and the hosted golden path at the pinned combination in
[run 38056873573](https://github.com/OmarAglan/Eco/actions/runs/38056873573).
Baa-LSP `ddb776b` records the admission and passed both hosts in
[run 38056992193](https://github.com/OmarAglan/Baa-LSP/actions/runs/38056992193).
`baa-lsp-log-v1` is admitted for production use; Baa-LSP's open gate is now
incremental document overlays or an in-process Baa frontend API.

**Inlay and self-contained tooling receipt (2026-08-12):** Baa's compiler-owned
contract passed on Windows/Linux in
[run 31588302507](https://github.com/OmarAglan/Baa/actions/runs/31588302507).
Baa-LSP's strict range/cancellation/real-process bridge and standalone packages
passed on both hosts after a transient Windows certificate-download rerun in
[run 31588386653](https://github.com/OmarAglan/Baa-LSP/actions/runs/31588386653).
Qalam's versioned client, source-safe Arabic overlays, and combined
Qalam + Baa-LSP + Baa + Nazm artifacts passed in
[run 31591831751](https://github.com/OmarAglan/Qalam-IDE/actions/runs/31591831751),
including Baa-to-Nazm object generation from an Arabic path in both package jobs.

**Structured log and naming receipt (2026-08-15):** Baa-LSP's opt-in,
telemetry-free `baa-lsp-log-v1` contract passed all Windows/Linux protocol and
package jobs in
[run 31876227451](https://github.com/OmarAglan/Baa-LSP/actions/runs/31876227451).
Qalam's strict local client, bounded plain-text Output presentation, replay
rejection, and combined ecosystem packages passed in
[run 31876292514](https://github.com/OmarAglan/Qalam-IDE/actions/runs/31876292514).
The follow-up migration from old-system `T*` names to explicit `Qalam*` names
passed in
[run 31876657973](https://github.com/OmarAglan/Qalam-IDE/actions/runs/31876657973).
The corrected fail-closed naming guard then passed the same Windows/Linux build
and package gate in
[run 31877079469](https://github.com/OmarAglan/Qalam-IDE/actions/runs/31877079469).

### E2.2 — ArbSh official shell and terminal boundary

**Outcome:** ArbSh becomes Eco's Arabic-first interactive shell, works as a
standalone terminal, and can be selected as Qalam's default shell without
duplicating shell parsing or build semantics inside the IDE.

- [x] Register ArbSh as an independently released ecosystem project with clear
      ownership and an exact workspace revision.
- [x] Establish the .NET 10/C# 14 baseline, unified build metadata, clean
      136-test Windows receipt, vulnerability audit, self-contained Windows
      publish checks, and Windows/Linux CI gates.
- [x] Freeze `arbsh-host-v1`: version discovery, UTF-8 logical input/output,
      working directory, environment, exit status, cancellation, and explicit
      interactive versus non-interactive modes. ArbSh `9978eba` ships the
      console host as `arbsh` with `--version`, `--command <line>`, and
      `--events=jsonl` (`arbsh-events-v1`); output is logical UTF-8 without a
      BOM, the environment is inherited unchanged, signals cancel with 130, and
      the exit codes 0/1/2/125/127/130 are final. 29 contract tests, including
      a real `arbsh` process, and all 236 ArbSh tests pass on Windows and Linux
      in [run 43202051840](https://github.com/RuqoomTech/ArbSh/actions/runs/43202051840).
      The contract's interactive items (VT grid, resize, history, completion),
      the Qalam panel, and installer lifecycle remain open below.
- [x] Add the reusable non-interactive structured-process core using
      argv/cwd/environment, UTF-8 stdin/stdout/stderr, exit/failure
      classification, and cancellation without a shell command string; its ten
      focused tests and all 146 ArbSh tests pass locally on Windows.
- [x] Route unresolved ArbSh commands through that structured process core
      while preserving built-in precedence, session working directory,
      bidirectional line-oriented pipelines, redirection, exit codes, separate
      stdout/stderr, launch failure, and cancellation. Nine focused tests and
      all 155 ArbSh tests pass locally on Windows; dedicated Arabic `تشغيل`
      dispatch for Baa/Takween remains separate below.
- [x] Own launched Windows process trees with a kill-on-close Job Object,
      expose the active ownership mode, fail closed when assignment fails, and
      verify cancellation removes a real descendant. Eleven focused runner
      tests and all 156 ArbSh tests pass locally on Windows at revision
      `e04e99bba7c573317d5f9b06d63102eac6e9842b`.
- [x] Implement Linux launch through util-linux `setsid` with direct argv,
      effective-PATH preflight, session verification, group termination, and
      the same cancellation plus normal-root-exit descendant tests. All 159
      ArbSh tests pass locally on Windows at revision
      `8ef3176ac9dee25135f37998d6cbe390a42ec524`.
- [x] Add typed incremental stdout/stderr streaming while retaining complete
      captured results, consume final pipeline output before the process exits,
      and brand the GUI, executable, and package with an original Arabic icon.
      All 161 ArbSh tests pass locally on Windows at revision
      `e94f7e785c698cfb1b3675da71c7ad3eef9e82fc`.
- [x] Raise the terminal's high-contrast Arabic typography, add bounded
      keyboard/mouse zoom, make `الأوامر` and bare `مساعدة` enumerate the full
      Arabic command catalog, and gate every command/parameter against missing
      Arabic metadata plus smoke execution. All 175 ArbSh tests pass locally on
      Windows at revision `4ee9179bb67468f765f0fc745713f29b27afd340`.
- [x] Obtain the Linux CI receipt for those process-group gates; macOS retains
      the visible transitional .NET tree-kill mode. All 175 ArbSh tests pass on
      both Windows and Ubuntu in
      [run 37796006742](https://github.com/RuqoomTech/ArbSh/actions/runs/37796006742)
      at revision `15b9dbbb6eee4d6bfc4c9e3b739897fe917b2b29`, with Linux
      asserting `setsid` process-group ownership for cancellation and
      normal-root-exit descendant cleanup. The run also fixes the one failing
      Linux test, which marked a file hidden by attribute rather than by the
      POSIX leading dot.
- [x] Polish the standalone terminal with Arabic application chrome and icon,
      a compact live working-directory panel, execution status, shortcut hints,
      larger typography, and focused GUI model tests.
- [x] Add ConPTY on Windows and PTY on Linux for foreground interactive
      processes, incremental stdin, resize, terminal control flow, and
      background jobs. The foreground slice is done on both platforms at
      ArbSh `a568df9`: the program started by `تشغيل` runs inside
      ArbSh.Terminal in a ConPTY pseudo console on Windows (UTF-8 code page,
      Job Object ownership) and a POSIX PTY on Linux (`posix_spawn` into its
      own session with the PTY as controlling terminal, process-group
      ownership), with line input and `Ctrl + C` cancellation. Windows and
      Ubuntu CI drive a real Baa program through it in
      [run 43197931447](https://github.com/RuqoomTech/ArbSh/actions/runs/43197931447).
      ArbSh `d46775c` adds the VT screen grid and resize: the program's
      output drives a cell grid (cursor control, erase, scroll regions,
      SGR colors, alternate screen), finished lines move to the scrollback
      while prompts, progress bars, and full-screen screens stay live, and
      ConPTY/PTY follow the terminal window size, verified with real
      processes on both platforms in
      [run 43222835473](https://github.com/RuqoomTech/ArbSh/actions/runs/43222835473).
      Keys go straight to the running program as xterm sends them, and plain
      foreground external commands run in the pseudo terminal, verified in
      [run 43841352168](https://github.com/RuqoomTech/ArbSh/actions/runs/43841352168).
      Rows stay live while on screen, so ConPTY's repaint after a resize no
      longer loses output (ArbSh `2fb9767`). Background jobs are done at
      ArbSh `d73ff46`: a trailing `&` runs the command on a copy of the
      session, `المهام` lists jobs and `أوقف` stops one with its process
      tree, and every host stops or waits for its jobs, verified on both
      platforms in
      [run 44069499812](https://github.com/RuqoomTech/ArbSh/actions/runs/44069499812).
      ArbSh 0.9.0 is published as
      [v0.9.0](https://github.com/RuqoomTech/ArbSh/releases/tag/v0.9.0)
      (`46f68ef`, unsigned). Background jobs ship in
      [v0.9.1](https://github.com/RuqoomTech/ArbSh/releases/tag/v0.9.1)
      (`effd5f2`, unsigned). Console-host `Ctrl + C`/`SIGTERM` cancellation
      and `رمز-الخروج` ship in
      [v0.9.2](https://github.com/RuqoomTech/ArbSh/releases/tag/v0.9.2)
      (`c49665b`, unsigned, [run 49290978596](https://github.com/RuqoomTech/ArbSh/actions/runs/49290978596)),
      which the kit packages at `dd5d9e2` in
      [run 49292810534](https://github.com/OmarAglan/Baa-Developer-Kit/actions/runs/49292810534).
      The console host's line editing and the terminal fixes that complete
      `arbsh-host-v1` ship in
      [v0.9.3](https://github.com/RuqoomTech/ArbSh/releases/tag/v0.9.3)
      (`a8978e9`, unsigned, [run 49487533004](https://github.com/RuqoomTech/ArbSh/actions/runs/49487533004)),
      which the kit packages at `708f32f` in
      [run 49488230598](https://github.com/OmarAglan/Baa-Developer-Kit/actions/runs/49488230598).
- [x] Make `تشغيل` invoke Baa single-file workflows and Takween projects through
      their public CLIs while preserving their exit codes and diagnostics.
      Single files compile with `baa -o` into a private temporary directory;
      projects run `تكوين تشغيل` from the nearest `مشروع.تكوين` root. Thirteen
      focused tests and all 195 ArbSh tests pass locally, and a Windows/Linux
      CI job runs real files and projects with the pinned Baa, Nazm, and
      Takween.
- [x] Add Qalam shell profiles and host the ArbSh CLI in its bottom terminal
      through PTY/ConPTY. Do not embed the Avalonia window in Qt. The pipe
      profile is done: Qalam `659893c` adds a shell button (system or
      ArbSh) whose choice is saved, runs `arbsh --interactive` from PATH or
      `QALAM_ARBSH_PATH` with the Eco tools on its PATH, and falls back to
      the system shell without it
      ([run 44123656174](https://github.com/OmarAglan/Qalam-IDE/actions/runs/44123656174)).
      ArbSh `effd5f2` keeps its output in logical order on pipes so Qt's
      BiDi shows it correctly. Qalam `1b48ab4` starts the console in the
      open folder, and its Linux CI job builds Baa, Nazm, Takween, and ArbSh
      at ArbSh's pins and runs `تشغيل` through ArbSh in Qalam's panel to
      build and run a Takween project
      ([run 47533389343](https://github.com/OmarAglan/Qalam-IDE/actions/runs/47533389343));
      the same test passes locally on Windows against the installed tools.
      Stopping ArbSh from the panel leaves no child process: ArbSh
      `94753c2` cancels the running command and its jobs on `SIGTERM` (and
      on `Ctrl + C` in its console host), Qalam `37c4a42` gives it time to
      do so on Linux, and killing it on Windows closes its Job Objects;
      ArbSh's host test covers both platforms
      ([run 47539719791](https://github.com/RuqoomTech/ArbSh/actions/runs/47539719791))
      and Qalam's panel test passes in
      [run 47540516861](https://github.com/OmarAglan/Qalam-IDE/actions/runs/47540516861)
      and locally on Windows.
      Output parity holds: Qalam `7993e2b` runs a Takween project with
      `arbsh --command "تشغيل; رمز-الخروج"` and requires the panel to show
      that output verbatim, including exit code 3 through ArbSh `4f43a46`'s
      new `رمز-الخروج`
      ([run 47652313276](https://github.com/OmarAglan/Qalam-IDE/actions/runs/47652313276),
      and locally on Windows).
      Qalam `e576e13` runs the same four tests on Windows in CI, building
      Baa, Nazm, and Takween with MSYS2 UCRT64 as ArbSh's CI does (Baa-linked
      programs fail against Qt's MSVCRT MinGW 13.1 with an undefined
      `_pei386_runtime_relocator`)
      ([run 49280882911](https://github.com/OmarAglan/Qalam-IDE/actions/runs/49280882911)),
      so ArbSh `0aca748` ticks host gate items 5 and 6. The same commit adds
      ccache, a cached Qt, and superseded-run cancellation to Qalam's CI.
      Qalam `6714cfc` runs the ArbSh profile on a pseudo-terminal (ConPTY on
      Windows, forkpty on Linux) drawn by a libvterm view, so ArbSh edits its
      own line; the system shell stays on pipes. ArbSh `2fe89c5` gives its
      console host ArbSh.Terminal's history, Tab completion, multiline input,
      and `Ctrl + C` line abandonment, redraws the prompt on resize, and no
      longer relaunches into Windows Terminal under a host that sets `TERM`.
      Qalam's `editsTheArbShLineInThePanel` and the four earlier panel tests
      pass on Windows and Linux
      ([run 49424373652](https://github.com/OmarAglan/Qalam-IDE/actions/runs/49424373652)),
      so ArbSh `89ee252` ticks gate item 3 and `arbsh-host-v1` is complete.
      They ship in ArbSh v0.9.3.
- [x] Package ArbSh independently; add it to Baa-Developer-Kit only after its
      standalone install/upgrade/repair/uninstall gates pass. ArbSh
      `0d36178` builds an Inno Setup installer with the shared Eco helpers
      (`arbsh.exe` alone in `bin` on PATH with ownership tracking, the terminal
      under `terminal`, Start menu and optional Explorer entries) plus a
      `.deb` (`/opt/arbsh`, `/usr/bin/arbsh`) and a portable `.tar.gz`. CI
      installs an older version, upgrades, repairs deleted files, runs the
      installed `arbsh` and terminal, and uninstalls on Windows and Linux with
      no leftover file, key, or PATH entry in
      [run 43206585037](https://github.com/RuqoomTech/ArbSh/actions/runs/43206585037).
      Unsigned by decision. Kit admission is tracked under E4.3.
- [x] Pass Arabic paths, spaces, long paths, multiline input, history,
      completion, cancellation, nested processes, and interactive Baa/Takween
      workflows on Windows and Linux. Standalone ArbSh.Terminal now has
      persistent Up/Down history, Tab completion of Arabic command names and
      paths, and multiline input (open quote or bracket, trailing `|`, or
      `Shift + Enter`), verified with the rest of the suite in
      [run 44065312379](https://github.com/RuqoomTech/ArbSh/actions/runs/44065312379)
      at ArbSh `6f092a7`. Inside Qalam the same checks pass through its
      pseudo-terminal on Windows and Linux
      ([run 49424373652](https://github.com/OmarAglan/Qalam-IDE/actions/runs/49424373652)).

**Gate:** the same ArbSh session can build and run a Takween project standalone
and inside Qalam on Windows/Linux, with equivalent output and no surviving
child process after cancellation.

### E2.3 — Shared Arabic interaction corpus

**Outcome:** Arabic text quality improves consistently without forcing C#,
C++, Qt, and freestanding C to share one runtime library.

- [x] Freeze `eco-arabic-text-corpus-v1` as logical input plus expected cursor,
      selection, grapheme, bidi, shaping, wrapping, clipboard, and path results.
- [x] Make ArbSh the corpus owner and reference terminal implementation.
- [x] Consume applicable hosted fixtures in Qalam and Pyramid-Engine.
- [ ] Define an explicitly bounded framebuffer/console subset for PyramidOS
      after its Arabic console milestone opens (Arabic shaping in the kernel
      console is outside PyramidOS 0.0.1).
- [x] Label unsupported Unicode/OpenType behavior honestly in each consumer;
      passing a bounded subset must not be described as full conformance.

Progress: ArbSh owns the corpus in
[`corpus/eco-arabic-text-corpus-v1`](https://github.com/RuqoomTech/ArbSh/tree/main/corpus/eco-arabic-text-corpus-v1),
frozen at `1.0.0` with grapheme, cursor, selection, shaping, bidi, clipboard,
wrapping, and path cases; ArbSh passes every case
([run 49527462292](https://github.com/RuqoomTech/ArbSh/actions/runs/49527462292)
at `3897037`). Wrapping cuts logical lines before reordering and keeps each row
in its paragraph's direction; paths draw each segment on its own so neighbouring
Arabic segments keep their order. ArbSh's console host now does both. Clipboard
cases list the texts ArbSh draws as the same row, since a host holding only rows
cannot tell them apart. Qalam's terminal panel passes every clipboard case
([run 49506011284](https://github.com/OmarAglan/Qalam-IDE/actions/runs/49506011284)
at `f37a2aa`). Qalam's editor passes every grapheme case and every cursor and
selection case except two it declares and keeps on purpose: backspace removes
one mark, and an arrow key collapses a selection to its edge
([run 49528971587](https://github.com/OmarAglan/Qalam-IDE/actions/runs/49528971587)
at `df3263a`). Pyramid-Engine's `Text.ArabicCorpus` passes 44 grapheme, cursor,
selection, shaping, and bidi cases, including the lam-alef ligature and numbers
ordered by a bounded UAX #9 subset, and declares one outside its owned subset:
a caret never rests inside a cluster
([run 49535368699](https://github.com/RuqoomTech/Pyramid-Engine/actions/runs/49535368699)
at `2d8379e`, pinned in the lock).

Each consumer now states what it does not support. ArbSh withdrew its claim of
complete UAX #9 compliance: its resolved levels match 347,849 of 490,846
Unicode `BidiTest.txt` cases (70.9%), a figure its conformance report prints and
guards against regression, and its console shaper covers the 36 basic letters
and lam-alef only (`df7e299`). Qalam states that Qt and HarfBuzz do its shaping
and bidi with no conformance claim of its own, and that its terminal panel draws
cells as programs wrote them (`4d351ca`). Pyramid-Engine's README and roadmap
already bound its owned subset. PyramidOS states its limits when it opens the
console subset above.

**Gate:** every consumer reports the same logical behavior for its declared
subset, while renderer-specific pixel output remains independently validated.

## E3 — Nazm shadow and parity integration

**Outcome:** Nazm covers Baa's emitted machine surface and occupies the normal
production assembler position; GAS remains an explicit, never-automatic rollback.

- [x] Inventory instructions, operands, directives, sections, symbols, and
      relocations emitted by the complete Baa Windows/Linux corpus.
- [x] Freeze the non-default shadow admission order and no-silent-fallback
      policy before adding an emitter or executable shadow flag.
- [x] Add Baa's canonical Arabic Nazm emitter, first behind the shadow flag and
      then through the admitted normal assembler path.
- [x] Compare assembly success, object structure, link behavior, runtime results,
      symbols, relocations, and diagnostics in CI.
- [x] Add source mapping for assembler diagnostics.
- [x] Permit no guessed bytes and no silent GAS fallback.

**Gate:** Baa quick/full/stress/release and both target suites pass through the
normal and shadow Nazm paths with an approved parity report, deterministic
artifacts, equivalent observable behavior, and a tested explicit GAS rollback.

**Closure receipt (2026-07-19; current heads reverified 2026-08-23):** the
100-source Windows/Linux corpus, canonical Arabic emitter, object/link/runtime
parity, source maps, deterministic artifacts, no-fallback behavior, and explicit
GAS rollback were approved in Baa admission runs
[29685512987](https://github.com/OmarAglan/Baa/actions/runs/29685512987) and
[29687846586](https://github.com/OmarAglan/Baa/actions/runs/29687846586), with
Takween consumer receipt
[29689709002](https://github.com/OmarAglan/Takween/actions/runs/29689709002).
The currently pinned Baa, Nazm, and Takween heads remain green in
[Baa 32570639621](https://github.com/OmarAglan/Baa/actions/runs/32570639621),
[Nazm 32569904579](https://github.com/OmarAglan/Nazm/actions/runs/32569904579),
and [Takween 32569904685](https://github.com/OmarAglan/Takween/actions/runs/32569904685).
E3 is closed. The in-process `nazm-api-v1` default was a separate admission
decision, recorded in the two steps below.

**Embedded default, step 1 (2026-10-10):** Baa `31a1978` links `nazm-api-v1`
from the pinned Nazm `14c6cf4` into release builds and keeps it opt-in;
`baa --version` names the linked Nazm version, revision and mode. Evidence on
Windows and Linux: integration tests and corpus object-byte parity against the
subprocess on an opt-in and a default build, plus the clean-machine installer
and package gates with no Nazm executable reachable, in
[Baa CI 38058131936](https://github.com/OmarAglan/Baa/actions/runs/38058131936);
the quick/full/stress/release ladder (34/52/82/83) on a default build with no
Nazm executable selected in admission run
[38058138839](https://github.com/OmarAglan/Baa/actions/runs/38058138839); and
the release-candidate ladder on the shipping configuration in
[38058141056](https://github.com/OmarAglan/Baa/actions/runs/38058141056).
No shipped default changed in step 1.

**Embedded default, step 2 (2026-10-10):** approved after the step 1 receipts.
Baa `f73fa4b` builds its release installer and Linux packages with the embedded
Nazm as the default assembler: `baa --version` reports
`Embedded Nazm 0.4.0 (14c6cf4...), default`, an installed compiler needs no
Nazm executable, and the Windows installer no longer asks for one. An explicit
`--nazm-path` or a non-empty `BAA_NAZM` still selects that executable in a
separate process, a missing one is exit 4 and never a fallback, and
`--assembler=gas` stays as the rollback. Evidence on Windows and Linux: the
clean-machine installer and package gates in `default` mode and the
integration tests with corpus object-byte parity in
[Baa CI 38059638256](https://github.com/OmarAglan/Baa/actions/runs/38059638256);
the release-candidate ladder (34/52/82/83) on the strict default build with
`BAA_NAZM` unset and no `نظم` on `PATH` in
[38059645752](https://github.com/OmarAglan/Baa/actions/runs/38059645752); and the
subprocess ladder (34/52/82/83) of the same commit in admission run
[38059648700](https://github.com/OmarAglan/Baa/actions/runs/38059648700).
The standalone `نظم` command keeps shipping as its own tool.

**Allocation-failure injection (2026-10-11):** Nazm `ea03ff1` routes every heap
request through one door and builds its sources a second time with an injector
that can fail any heap request or arena allocation. Its tests fail each of the
830 ELF64 and 823 COFF allocation points behind `nazm-api-v1` across 14
sources, alone and as an exhausted heap, and require
`NAZM_STATUS_OUT_OF_MEMORY`, an empty result, and no live heap block. The
command is failed at every point too, one process each, and must exit 2 with
an Arabic message, no partial object or listing, and an untouched source file.
The sweep found and fixed a diagnostic-string leak in the API, an I/O status
where memory was the cause, and a source/output path guard that answered
"different" when it ran out of memory. Linux CI now runs all of CTest under
ASan and UBSan. Evidence on Windows and Linux:
[Nazm CI 38139822042](https://github.com/OmarAglan/Nazm/actions/runs/38139822042).
Baa `8fc9653`, Takween `e166c84`, Baa-LSP `d3bcf79`, and Kit `de693ba` moved
to that revision the same day: Baa CI 38140413339 and its release-candidate
ladder 38140413886, Takween 38141002459, Baa-LSP 38141005539, and the kit's
per-user and all-users lifecycle 38141542530.

**Lexer and parser fuzzing (2026-10-11):** Nazm `8e80779` adds a seeded fuzz
suite over the injected build. Each run generates 6000 inputs (raw bytes,
vocabulary soup, programs built line by line, and mutations of the 14 shipped
sources), assembles each to ELF64 and COFF, and requires an object or Arabic
diagnostics: no crash, no leak, no internal error, no diagnostic that is not
valid UTF-8, and the same answer when asked twice. One input in four is
assembled again with random allocation points failing. The fuzzing found and
fixed three defects: ill-formed UTF-8 was accepted inside comments and string
literals, a diagnostic that echoed a long name was cut inside a character, and
number literals beyond 64 bits wrapped through signed overflow instead of
being rejected. Twelve further seeds at 20000 inputs per generator, four with
undefined behavior trapped, found nothing more. The suite is a seeded
regression gate, not a coverage-guided campaign. Evidence on Windows and on
Linux under ASan and UBSan:
[Nazm CI 38142058580](https://github.com/OmarAglan/Nazm/actions/runs/38142058580).
Baa `cb687ed` builds with that revision and emits none of the newly rejected
forms (Baa CI 38142164273, release-candidate ladder 38142216525); Takween
`65110fc` (38142190688), Baa-LSP `f74a507` (38142193111), and Kit `c15b4cf`
(38143021354) follow. The published 0.6.0 artifacts still carry Nazm
`14c6cf4`.

**Compatibility policy (2026-10-11):** Nazm `0a3f397` adds
`Docs/COMPATIBILITY.md`. For the C API, the source format, the object file,
the capability document, the command line, and diagnostics it says what is a
break, what is an addition, and what is a fix, and the smallest release that
may carry each before and after 1.0. A break enters with an Arabic migration
diagnostic that names the replacement, never with an alias. Adding a register
name or a `NazmStatus` value is a break; adding an instruction name is not,
because a word before a colon is a label definition and an instruction name
in operand position is a label reference. Diagnostic wording and listing
columns are outside the contract. Tests stand behind the text:
`unit_test_api` pins every status and format value, the size of every public
struct and the offset of every field on a 64-bit host, rebuilds the
fingerprint from its parts, and assembles an instruction name used as a
symbol for ELF64 and COFF; `integration_api_fingerprint_contract` rejects a
CMake version that the header does not carry. Nothing under `src/` or
`include/` changed, so the library Baa embeds is the same code as at
`8e80779`. Evidence on Windows and Linux:
[Nazm CI 38145374602](https://github.com/OmarAglan/Nazm/actions/runs/38145374602).
Baa `394acb1` (CI 38145496435), Takween `10cffc9` (38145945086), Baa-LSP
`e07fbb4` (38145948459), and Kit `4f3a67f` (38146197202) follow; Baa's release-candidate
ladder was not rerun for a documentation-and-tests revision and last passed
in 38142216525 at `cb687ed`. One gap is recorded rather than closed: the
fingerprint names a release, not a revision, so every revision between 0.4.0
and the next release reports the 0.4.0 fingerprint, and a consumer of an
untagged revision must add the revision to its cache identity. Baa's cache
key does not do that today.

**1.0 readiness review (2026-10-11):** Nazm `e405681` adds
`Docs/READINESS.md`, the list of conditions for Nazm 1.0 across instructions,
outputs, tests, documentation, and the release. The criterion is the
compatibility policy: a condition is anything whose later correction would be
a break. The list rests on measurement rather than on roadmap ticks. The
instruction, register, and directive names were cross-checked between the
keyword table, the capability document, and the terminology reference. Merged
line coverage of the library was 92.7% before the review and 93.2% after its
tests. A new test, `differential_register_matrix_gas`, generates 116,442
statements that put every register in every operand position of every
implemented form, assembles them through the real command line, and compares
the disassembly with GNU as; it runs on Windows and on Linux under Release
and under ASan and UBSan. It found no wrong byte: 363 statements differ in
bytes only, where GNU as writes the short accumulator-immediate form and Nazm
the general one. Of 28 conditions, 10 are met, 13 are open, and 5 are owner
decisions: whether to declare the 16-bit widening forms the encoder already
accepts, whether to freeze the 80 register names or reserve their prefixes,
whether to keep or tighten the literal pattern rule, how an untagged revision
is identified in the fingerprint, and whether 1.0 ships signed. The open
conditions include an executed test of the 64-bit absolute relocation path, a
differential for symbolic forms, the multi-file DWARF paths, COFF link-and-run
and coverage in Nazm's own CI, and a Linux archive with a clean-machine
receipt. The revision changes documentation and tests only; nothing under
`src/` or `include/` changed, so the library Baa embeds is the same code as
at `8e80779`. Evidence on Windows and Linux:
[Nazm CI 38152050738](https://github.com/OmarAglan/Nazm/actions/runs/38152050738).
Baa `b0d112c` (CI 38152306495), Takween `1b73a6c` (38152891667), Baa-LSP
`34349af` (38152894658), and Kit `f43acca` (38153184683) follow; Baa's release-candidate
ladder was again not rerun and last passed in 38142216525 at `cb687ed`.
Nazm's next gates were the owner decisions and the open conditions in
`Docs/READINESS.md`.

**1.0 conditions closed (2026-10-13):** Nazm `4a4da86` takes the five owner
decisions and closes the thirteen open conditions; `Docs/READINESS.md` has no
row left open. The decisions: declare the 16-bit widening forms; reserve the
prefixes `سجل_`, `مؤشر_` and `فهرس_` for register names instead of freezing
the 80 names; keep the literal pattern rule and test it; keep the fingerprint
a release identity and make consumers of an untagged revision add the
revision; ship 1.0 unsigned. Unlike the two revisions before it, this one
changes library source. Two faults were found by the new tests and fixed: a
jump or call whose target was neither a label nor a 64-bit register was
encoded with a zero displacement and is now rejected, and `.محاذاة` did not
raise the section alignment recorded in the object. New gates: a differential
that links the symbolic forms through GNU `ld` and compares the linked bytes
with GNU as, link-and-run for COFF and ELF, a `readelf` check of a two-file
line table, a libFuzzer target with its own CI job, line coverage of `src/`
in CI with a 90% floor (95.4% measured on Windows), a Linux archive checked
in a container with no compiler, and a UTF-8 check of tracked text. Nazm runs
34 CTest tests and 483 Unity tests on Windows. Evidence on Windows, Linux and
the fuzz job:
[Nazm CI 38382405665](https://github.com/OmarAglan/Nazm/actions/runs/38382405665).
Baa `f400dc8` (CI 38383101702) escapes user names that start with a reserved
prefix as `رمز_باء_<name>` and adds the embedded Nazm revision to its object
cache slot, which closes the gap recorded on 2026-10-11; because Nazm source
changed, its release-candidate ladder was rerun and passed in 38383102240.
Takween `00d5514` (38383127452), Baa-LSP `7ec7686` (38383133388), and Kit
`c0e013a` (38384310500) follow. The Nazm version is still 0.4.0. Its next
gate was cutting 0.5.0, which carries the breaking changes, and building the
three consumers on it before 1.0.

**Nazm 0.5.0 and 1.0.0 cut (2026-10-14):** Nazm 0.5.0 (`a68c6c3`, CI
38396743935) and then 1.0.0 (`f58faf0`, tag CI
[38537749982](https://github.com/OmarAglan/Nazm/actions/runs/38537749982)) were
released unsigned. Each differs from `4a4da86` only in the version, capability
digest and fingerprint. The v1.0.0 GitHub release carries
`nazm-setup-1.0.0-x64.exe`, the Linux archive and their SHA-256 files. Baa
`5c17301` embeds Nazm 1.0.0 (CI 38538101351; release-candidate ladder
38538101494). Takween `eedb7b0` (CI 38541291285) adds the Arabic package commands
`أضف/احذف/حدّث/ابحث`, NFC package identity, and `نطاق/اسم` namespaces; an
unnamespaced v1 name keeps its exact bytes. Baa-LSP `0bbaad1` (CI 38538172972)
applies incremental `didChange` overlays to its document copies; Baa still
analyses the whole text in a separate process, so an in-process frontend API
remains open. Kit `0e25d5d` (CI 38541871622) packages Nazm 1.0.0. While writing the
Takween commands it was found that Baa evaluates both operands of `&&` and
`||` (`Baa/src/middleend/ir_lower_expr_impl.c`), contrary to its language
reference; Takween guards are nested `إذا` blocks until Baa short-circuits.

**Short-circuit and in-process frontend pin (2026-10-15):** Baa `8c6cbcf` (CI
[38554056390](https://github.com/OmarAglan/Baa/actions/runs/38554056390);
release-candidate ladder 38709588232) evaluates the right operand of `&&` and `||`
only when the left one does not decide the result. The larger frames that this
produced exposed a Windows bug: a prologue that reserved more than a page with a
single `sub rsp` skipped the stack guard page, and Takween's 21 KiB parser frame
crashed `takween check` about one run in four. Baa now reserves frames larger
than 4 KiB a page at a time and touches each page on COFF targets. The same
revision ships `baa-frontend-api-v1`, a library that runs the Baa frontend inside
the caller's process with `baa`'s own arguments, verified on Windows, Linux and
Linux-ASan. Takween `a77404c` (CI 38554112869) restores single `&&`/`||` null
guards. Baa-LSP `ab9a105` (CI 38554167584) links that library when built with
`BAA_LSP_BAA_FRONTEND_DIR` and selects it with `--frontend=auto|process|in-process`;
each change still re-analyses the whole document, and the Qalam-built copy in the
Kit keeps the process path while Qalam stays frozen. Kit `105b661` (CI 38709673843)
packages these revisions.

## E4 — Local packages before a public registry

**Outcome:** package semantics are proven without prematurely operating a
public service.

- [x] Add local/transitive path dependencies to typed manifests and compiler plans.
- [x] Add pinned Git dependencies with structured Git argv, exact commits, and
      offline reuse of a commit-addressed checkout.
- [x] Define and implement deterministic SemVer selection plus immutable
      SHA-256 archive identity for an explicit local package index.
- [x] Finish the deterministic local archive format, bounded safe extraction,
      vendoring, explicit offline verification, and Baa/target constraints.
- [x] Define registry namespaces and an explicit Unicode NFC identity migration;
      do not change the byte-exact v1 identity contract silently. Takween
      `eedb7b0` (2026-10-14): `نطاق/اسم` names, an NFC-closed identity set that
      rejects decomposed manifest names, and unchanged bytes for unnamespaced
      v1 names; namespace ownership stays with the E4.2 registry.
- [x] Generate deterministic `takween-lock-v1` state for exact transitive path/Git
      nodes, sources, parent edges, selected Baa target, and Git commits.
- [x] Add local-index archive resolution with exact SemVer selections and
      immutable archive hashes to the lock contract; network registry access is
      explicitly absent.
- [x] Add an externally populated content-addressed cache foundation and prove
      locked rebuild/run offline.
- [x] Keep `baalib` bundled with the SDK.
- [x] Publish higher-level official libraries as ordinary versioned packages.
- [x] Forbid implicit install/build lifecycle scripts in the first package format.

**Official packages (2026-10-19):** Takween `7794452`..`6ee36fe` (CI
[39271303026](https://github.com/OmarAglan/Takween/actions/runs/39271303026))
adds `تكوين حزّم` (`pack`). It writes the manifest and the files listed in
`[الحزمة] الملفات` into a sorted, deterministic `takween-archive-v1` and
registers it in a local `takween-index-v1`. Index rows name archives relative to
the index directory, so the whole directory can move. A published version is
immutable: repacking changed bytes under the same version is rejected and leaves
the archive and the index untouched. Unsafe paths and an explicitly listed
manifest are rejected. The official `باء/نصوص` 1.0.0 (search, slicing,
trim, replace, split and join) and `باء/اختبار` 1.0.0 (assertions and a pass/fail
summary) live in `Takween/مكتبات/` as ordinary packages with their own test
targets. CI packs both on Windows and Linux with identical SHA-256 digests and
uploads them as an artifact. The suite adds both to a consumer from a moved
index, locks them as archive nodes and builds `--locked`. No registry is
involved. Kit `ada95e7`
(CI 39272242578) packages this Takween revision.
Limits: the libraries ship from the Takween repository, not their own; they are
not bundled in the Kit; and a development-tree `baa` needs `BAA_STDLIB` to find
`baalib.baahd`.

### E4.1 — GCC-like SDKs and transactional tool environments

**Outcome:** compiler distribution, globally installed tools, and locked project
dependencies are separate layers with no implicit cross-layer writes.

**Distribution decision:** do not reproduce MSYS2 as an operating-system package
manager. Ship Baa as an immutable, GCC-style SDK/sysroot; borrow MSYS2's useful
transaction, file-ownership, and named-environment ideas only for installing SDKs
and developer tools. Takween remains the npm-like owner of project libraries,
but resolves them from the manifest and committed lockfile instead of a mutable
global package tree. The first release works from local/signed archives; a public
registry remains a later E4.2 service.

- [x] Define an immutable, versioned Baa SDK layout containing Baa, Nazm,
      `baalib`, headers, runtimes, and target files, with structured discovery
      comparable to a compiler sysroot rather than hard-coded physical paths.
- [x] Freeze a `baa-sdk-v1` archive/metadata contract and make Takween install,
      verify, discover, select, and remove SDKs atomically without executing
      package-provided scripts.
- [x] Allow multiple Baa SDK versions and targets to coexist and let Takween pin
      the selected SDK identity in project plans and locks.
- [x] Add a content-addressed tool store and named environments for user-installed
      command-line tools on Windows and Linux.
- [x] Add a transactional installed-package database with file ownership,
      preflight conflict detection, atomic commit/rollback, and safe removal.
- [x] Keep third-party project dependencies out of SDK and tool prefixes; they
      remain manifest/lock-driven even when a matching tool package is installed.
- [x] Expose Arabic-first environment/install/remove/list/owner commands and
      structured events for Qalam without implicit lifecycle scripts.

**Gate:** two Baa SDK versions coexist, a tool can be installed and removed from
a named environment transactionally, and two differently locked projects build
reproducibly without depending on the active global environment.

**Gate closed (2026-10-17):** Baa `16f972a`..`dcf3a0c` (CI
[38721496205](https://github.com/OmarAglan/Baa/actions/runs/38721496205)) defines
the `baa-sdk-v1` layout and archive. It holds Baa, Nazm, `baalib`, the stdlib,
the target files and, on Windows, GCC as the linker. The linker is a named,
replaceable SDK component because Eco plans its own linker. Baa ships a
deterministic packager and `--sdk-info=json` discovery. Takween `0de87f6`..`a597c5d`
(CI [39015191013](https://github.com/OmarAglan/Takween/actions/runs/39015191013))
unpacks SDK archives with its own gzip/ustar reader and runs nothing from them.
It installs, verifies, lists and removes SDKs atomically, and three versions
coexist in the store. Takween selects one SDK per project and pins its version,
host and archive hash in `تكوين.قفل` and the plan. A locked SDK that is missing
is an error, never a silent PATH fallback. User CLI tools come from `baa-tool-v1`
archives into a store addressed by archive SHA-256, then copy into named
environment prefixes. A database records who owns each file. Install and
remove run as journaled transactions with preflight conflict detection, and
the next locked operation rolls an interrupted one forward or back. Remove
keeps edited files. Commands are `أداة ثبت|احذف|قائمة|مالك` and
`بيئة أنشئ|احذف|مسار|قائمة` with `tool_install`/`tool_remove` events, and no
lifecycle scripts run. The suite has two projects with different locks and a
tool environment first on PATH that holds a fake `baa`. Both projects build
`--مقفل` after `تنظيف`, and their plans and locks stay unchanged. Kit `1a9e11e`
(CI 39015461323) packages these revisions.
Limits: only SDKs for Takween's own host install, so other targets can sit in
the store but are not selectable yet. Removal leaves empty directories. The
tool store has no garbage collection. There is no in-place tool upgrade.

### E4.2 — Signed remote registry and publishing

- [ ] Add signed immutable repository snapshots, namespace ownership, key
      rotation/revocation, license/target/Baa metadata, and a safe yank policy.
- [ ] Add a compact compressed transport envelope while preserving the current
      deterministic file-list, hash, and bounded-extraction semantics.
- [ ] Add Arabic-first search/add/remove/update and publish workflows; reserve
      install for SDK/tool environments so project state remains lock-owned.
- [ ] Open a public service only after SDK/conformance and cross-platform
      transaction/security gates pass.

**Gate:** a multi-package workspace resolves and rebuilds reproducibly offline.
A public registry remains deferred until the Baa SDK/conformance gates allow it.

### E4.3 — Coordinated developer-kit distribution

**Outcome:** Baa-Developer-Kit is the release orchestrator for admitted tools,
not a second owner of their installed files.

- [x] Freeze `eco-installer-manifest-v1` for component identity, hashes,
      ordering, health checks, and Qalam-owned Baa-LSP recording.
- [x] Prove current-user install, real upgrade, repair, health checks, and clean
      uninstall locally for the 0.2.0 kit.
- [x] Pass the all-users `Program Files` lifecycle on a clean Windows worker.
      Kit `4d3e756`, CI run 37769971047 (2026-10-08): isolated per-user and
      all-users machine-PATH install, repair, runtime, and uninstall on a
      fresh `windows-latest` runner.
      Rebuilt at Nazm `14c6cf4`, Baa `246ed36`, Takween
      `1f25f86`, Baa-LSP `d2eabdc`, Qalam `f682bd9`: Kit `639404c`, CI run
      38051624676 (2026-10-10), same per-user and all-users lifecycle.
      Rebuilt with the embedded Nazm default at Nazm `14c6cf4`, Baa
      `8606d37`, Takween `e5c3d04`, Baa-LSP `5e3d5c9`, Qalam `f682bd9`: Kit
      `96b4ddd`, CI run 38062166442 (2026-10-10), same lifecycle; the installed Baa
      reports the embedded default and builds a program with no Nazm on PATH.
      Takween and Baa-LSP changed only their CI pin to that Baa.
      Rebuilt at Nazm `ea03ff1`, Baa `8fc9653`, Takween `e166c84`, Baa-LSP
      `d3bcf79`, Qalam `f682bd9`: Kit `de693ba`, CI run 38141542530
      (2026-10-11), same lifecycle. Rebuilt at Nazm `8e80779`, Baa `cb687ed`,
      Takween `65110fc`, Baa-LSP `f74a507`, Qalam `f682bd9`: Kit `c15b4cf`, CI
      run 38143021354 (2026-10-11), same lifecycle. Rebuilt at Nazm `0a3f397`,
      Baa `394acb1`, Takween `10cffc9`, Baa-LSP `e07fbb4`, Qalam `f682bd9`: Kit
      `4f3a67f`, CI run 38146197202 (2026-10-11), same lifecycle. Rebuilt at
      Nazm `e405681`, Baa `b0d112c`, Takween `1b73a6c`, Baa-LSP `34349af`, Qalam
      `f682bd9`: Kit `f43acca`, CI run 38153184683 (2026-10-11), same lifecycle.
      Rebuilt at Nazm `4a4da86`, Baa `f400dc8`, Takween `00d5514`, Baa-LSP
      `7ec7686`, Qalam `f682bd9`: Kit `c0e013a`, CI run 38384310500
      (2026-10-13), same lifecycle. Rebuilt at Nazm 1.0.0 `f58faf0`, Baa
      `5c17301`, Takween `eedb7b0`, Baa-LSP `0bbaad1`, Qalam `f682bd9`: Kit
      `0e25d5d`, CI run 38541871622 (2026-10-14), same lifecycle. Rebuilt at Baa
      `8c6cbcf`, Takween `a77404c`, Baa-LSP `ab9a105`: Kit `105b661`, CI run
      38709673843 (2026-10-15), same lifecycle. Rebuilt at Baa `dcf3a0c`,
      Takween `a597c5d`: Kit `1a9e11e`, CI run 39015461323 (2026-10-17), same
      lifecycle.
- [x] Prove Baa's own release artifacts on clean machines. Baa `b5f4383`
      (2026-10-10): the release-candidate ladder passed quick 34/34, full
      52/52, stress 82/82, and release 83/83 on Windows and Linux in run
      38045945587; the Windows installer on a fresh runner and the `.deb` and
      `.tar.gz` in a fresh `ubuntu:24.04` container without a C toolchain
      passed install, compile, run, and removal in run 38045707261. The Linux
      gate found and fixed an installed compiler that could not find its
      standard library and a `.deb` that did not declare its linker.
- [x] Give Nazm-assembled Linux objects a non-executable stack marking. Nazm
      `14c6cf4` (2026-10-10) ends every ELF64 object with an empty
      `.note.GNU-stack`; its CI links with `ld --fatal-warnings` and requires
      an `RW` `GNU_STACK` segment (run 38049146917). Baa `388b539` builds with
      that revision, and its clean-container gate fails on the linker warning
      for the Nazm and GAS paths (run 38049326563); the release-candidate
      ladder passed again on both hosts in run 38049343387.
- [x] Publish Baa 0.6.0 and Nazm 0.4.0 (2026-10-10), unsigned by decision.
      Baa tag `v0.6.0` and branch `release/v0.6.0` name the documentation-only
      release commit `4438abe`; the published installer, `.deb`, and `.tar.gz`
      with their SHA-256 files are the artifacts of Baa CI run 38065099777 on
      it. Nazm tag `v0.4.0` names `14c6cf4`, the exact source embedded in that
      Baa, with the installer of CI run 38049146917. At publication Takween,
      Baa-LSP, and the kit built against Baa `8606d37`, which differs from the
      tag only in documentation; they have since moved past the tag with the
      Nazm revisions recorded under E3. The kit itself is not published.
- [ ] Sign every public installer and the kit with a valid Authenticode chain.
- [x] Add ArbSh as an independently owned component only after E2.2's
      standalone installer gate passes. The kit embeds ArbSh's own installer
      as an optional, unchecked task (`/MERGETASKS="arbsh"` when silent), and
      its lifecycle on a clean runner installs, probes, drives `تشغيل`, and
      removes it (kit run 43209566204 at `035a9d8`). With all of E2.2 passed,
      the task is checked by default since kit `e53cae3` (run 49502394989);
      `/MERGETASKS="!arbsh"` deselects it and an upgrade keeps the earlier
      choice.
- [x] Give every tool installer and the kit one professional appearance
      (2026-11-12): Inno Setup's Windows 11 style follows the system light or
      dark theme without bevels and keeps each tool's artwork in both. All
      five tool CIs and the kit lifecycle passed on the restyled revisions.
- [ ] Keep Pyramid-Engine and PyramidOS as optional, separately released
      workloads rather than inflating the default language developer kit.

**Gate:** a clean machine installs, upgrades, repairs, verifies, and removes the
admitted toolset without PATH collisions, orphaned files, or hidden developer
tool dependencies.

**Foundation receipt (updated 2026-08-01):** Takween resolves the highest matching
SemVer from `takween-index-v1`, verifies the selected local archive with Baa's
portable SHA-256 primitive, safely extracts into a digest-addressed cache,
records the exact choice in `takween-lock-v1`, vendors deterministically, and
supports explicit offline verification. Multi-package workspaces are implemented;
the next gates are the separated SDK/tool environment and signed-registry tracks.

## E5 — PyramidOS mixed-build experiment

**Entry condition (met 2026-12-25 by PyramidOS `v0.0.1`):** PyramidOS's native
ABI milestone (M5, spec 0006) is done, so a Baa module has a defined ABI to
target. The architecture target is decided: PyramidOS adopted x86-64, so Baa,
Nazm, and Takween need no i386/ELF32 target and no hybrid.

- [ ] Freeze entrypoint, calling convention, object format, sections, relocation,
      and forbidden runtime behavior.
- [ ] Link one pure, non-driver Baa module into the C++20 x86-64 kernel.
- [ ] Build the image through a Takween OS profile and boot in QEMU.
- [ ] Prove the final kernel has no hidden CRT/libc dependency.

**Gate:** one non-trivial mixed module boots and passes `diagnose` without
weakening PyramidOS's native build or rollback path.

## E6 — Pyramid-Engine Baa scripting experiment

**Entry condition:** Pyramid-Engine reaches its verified Windows vertical slice
and Baa freezes the hosted embedding prerequisites. C++ remains the behavioral
reference until parity is demonstrated.

- [x] Register Pyramid-Engine as an ecosystem runtime consumer without adding
      it to the hosted compiler/build dependency chain.
- [ ] Freeze a narrow hosted ABI/FFI for calling Baa functions from C++ and
      calling an approved engine API from Baa.
- [ ] Define Baa runtime ownership, allocation, strings, errors, threads,
      module loading, debugger hooks, and hot-reload state migration.
- [ ] Compile one gameplay-only Baa module and load it from an existing C++
      example; do not begin with graphics, platform, or engine-core rewrites.
- [ ] Add deterministic reload, crash containment, version mismatch, and
      Windows packaging tests.
- [ ] Let Qalam edit and debug the Baa gameplay module through Baa-LSP; the
      future Pyramid editor continues to own scene/asset authoring UI.
- [ ] Consider Takween orchestration only after it can represent the mixed
      CMake/native+Baa graph without replacing Pyramid-Engine's validated CMake
      build prematurely.

**Gate:** one gameplay module can be built, loaded, debugged, reloaded, and
rolled back without destabilizing the native reference application.

## Definition of ecosystem readiness

The core hosted toolchain is ready for a coordinated release only when E0–E3
are closed, the hosted golden path has a repeatable CI receipt, and the pinned
versions in `ecosystem.lock.json` match tested release artifacts. ArbSh joins a
default developer-kit release only after E2.2 and its installer gate pass.
Pyramid-Engine and PyramidOS may remain explicit preview consumer tracks; they
must not block or weaken the hosted language tools.
