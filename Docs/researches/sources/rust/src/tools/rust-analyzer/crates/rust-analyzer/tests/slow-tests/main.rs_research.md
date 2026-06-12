# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/tests/slow-tests/main.rs

## Purpose
This is the top-level slow integration test module for rust-analyzer. It runs full in-memory LSP sessions and exercises features that require cargo workspaces, sysroot discovery, rustfmt, build scripts, proc macros, or workspace-wide behavior.

## Important APIs and Data Structures
The file declares slow-test modules `cli`, `flycheck`, `ratoml`, `support`, and `testdir`. Tests use LSP request/notification types, rust-analyzer extension requests such as `Runnables`, `OnEnter`, and `GetFailedObligations`, plus `Project`, `project`, and `TestDir`.

## Control Flow
Most tests build a fixture project, start a `Server`, wait for workspace loading, send one or more typed LSP requests, and compare JSON responses with wildcard support. Covered scenarios include stdlib completions, inlay hint resolution, cargo script dependency changes, runnables and working directories, formatting and range formatting, missing-module code actions, responsiveness while diagnostics run, DOS line endings, build-script out dirs, proc macro resolution, will-rename edits, file exclusion, and failed trait obligations.

## Dependencies
The file depends on cargo, rustfmt, optional nightly rustfmt, proc macro building, sysroot discovery, LSP types, serde JSON, `stdx::format_to_acc`, and the local support harness.

## Integration Points
This is the broadest server/client integration surface in the listed files. It validates request handlers, configuration, workspace discovery, VFS updates, cargo metadata, build scripts, proc macro loading, diagnostics scheduling, and protocol extensions.

## Risks
The tests are intentionally slow and environment-sensitive. Some skip in CI or require nightly. Exact JSON expectations are vulnerable to protocol shape changes, path normalization, and ordering, though support wildcards reduce this.

## Test/Build Signals
The signal is the slow-test suite with slow tests enabled. Passing tests indicate end-to-end LSP behavior across cargo, formatting, proc macros, config, and analysis features.
