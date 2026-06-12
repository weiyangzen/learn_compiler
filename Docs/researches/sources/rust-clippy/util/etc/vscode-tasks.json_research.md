# Research: sources/rust-clippy/util/etc/vscode-tasks.json

## Purpose
VS Code task definitions for common Clippy development commands.

## Important APIs/Data Structures
Defines tasks for `cargo check`, `cargo dev fmt`, `cargo uitest`, `cargo test`, and `cargo bless`; sets `RUST_BACKTRACE=1` for UI tests.

## Control Flow
VS Code exposes these as shell tasks, with `cargo check` as default build and `cargo uitest` as default test task.

## Dependencies
Depends on VS Code task schema version 2.0.0 and local Cargo commands available in the Clippy checkout.

## Integration Points
Provides editor integration for build, test, formatting, and blessing workflows.

## Risks
Commands assume the workspace root and installed developer tooling; the commented `TESTNAME` must be manually edited for focused UI tests.

## Test/Build Signals
Running tasks should invoke the same cargo commands used by command-line development.
