# Research: sources/rust/src/tools/miri/bench-cargo-miri/backtraces/src/main.rs

## Purpose

This benchmark captures a runtime backtrace, converts raw frames into `BacktraceFrame` values, resolves symbols, and formats selected frame fields into a `String` instead of printing them.

## Important APIs and Data Structures

Important APIs are `backtrace::trace`, `BacktraceFrame::from`, `Backtrace::from`, `Backtrace::resolve`, `Backtrace::frames`, and `std::fmt::Write::writeln!`. The main data structures are a `Vec<BacktraceFrame>` and an output `String` used as a sink.

## Control Flow

`main` initializes an empty frame vector, calls `backtrace::trace` with a closure that clones each raw frame and pushes a converted frame, constructs a manual `Backtrace`, resolves it, then iterates frames and writes instruction pointer, symbol address, module base address, and symbol list debug output to a string.

## Dependencies

It depends on the external `backtrace` crate and the standard formatting API. Symbol resolution indirectly uses the backtrace crate's object/debug-info dependencies from the lockfile.

## Integration Points

The file is a cargo-miri benchmark entry point. It integrates with the benchmark manifest and lockfile and with Miri's handling of closures, allocation, debug formatting, backtrace-related library code, and platform symbol metadata.

## Risks

The benchmark intentionally avoids stdout churn, so deleting the string sink could undercut the intended formatting workload. Backtrace behavior can vary by platform and debug info availability, which can affect performance comparisons.

## Test and Build Signals

Signals are successful `cargo run --locked` and execution under `./miri bench`. A useful behavioral check is that the program completes without panics from `writeln!` or symbol resolution.
