# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/tests/slow-tests/flycheck.rs

## Purpose
This file tests flycheck diagnostics flowing from cargo or an override command into LSP publish-diagnostics notifications, including diagnostic clearing after source edits.

## Important APIs and Data Structures
The tests use `Project::with_fixture`, `.with_config`, `.server()`, `wait_until_workspace_is_loaded`, `wait_for_diagnostics`, `wait_for_diagnostics_cleared`, and `write_file_and_save`.

## Control Flow
Each test creates a minimal Cargo project, enables `checkOnSave`, waits for workspace loading, and then either expects an unused-variable diagnostic or edits the source to remove the warning and expects empty diagnostics. Two override-command tests are ignored because they can hang.

## Dependencies
It depends on `test_utils::skip_slow_tests` and the local support harness. Runtime behavior depends on rust-analyzer flycheck, LSP diagnostics, `rustc`, cargo, and file-save notifications.

## Integration Points
These tests bridge configuration, file edits, flycheck process execution, diagnostic conversion, and LSP notification delivery. Override-command cases cover user-provided check commands with `$saved_file`.

## Risks
Process-driven diagnostics are timing-sensitive and can be flaky; this is explicitly documented by ignored tests. Matching diagnostic text by substring is robust to ranges but not to rustc wording changes.

## Test/Build Signals
Passing non-ignored tests signal that default check-on-save diagnostics appear and clear. Ignored tests remain useful manual signals for override command behavior after hang fixes.
