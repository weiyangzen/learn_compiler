# Research: sources/rust/src/build_helper/src/util.rs

## Purpose

This module contains miscellaneous build-helper utilities for process failure handling, command execution, and parsing `.gitmodules`.

## Important APIs and Data Structures

Important APIs are the exported `exit!` macro, `detail_exit`, `fail`, `try_run`, and `parse_gitmodules`. `try_run` executes a command and reports failure; `parse_gitmodules` returns submodule paths from a target directory's `.gitmodules` file.

## Control Flow

Failure helpers choose normal process exit versus panic behavior in test mode. `try_run` runs a `Command`, checks the exit status, optionally prints the failed command, and returns `Result<(), ()>`. `parse_gitmodules` reads `.gitmodules` line by line and extracts values from `path = ...` entries.

## Dependencies

It depends on `std::process::Command`, file I/O, buffered line reading, `Path`, and `CiEnv` for test/CI-aware exit behavior.

## Integration Points

Bootstrap scripts and helper crates use these utilities for consistent command invocation and submodule discovery. The `exit!` macro provides a crate-wide shorthand for fatal exits.

## Risks

Abrupt process exits can make library use difficult if called from contexts expecting errors. `.gitmodules` parsing is line-oriented and assumes conventional formatting. Command output handling should preserve enough context for CI debugging.

## Test and Build Signals

Signals are callers receiving expected success/failure from `try_run`, correct submodule path extraction from repository `.gitmodules`, and tests avoiding accidental process termination through test-aware paths.
