# Research: sources/rust/tests/ui/sanitizer/realtime-blocking.rs
## Purpose
This listed file exercises compiler sanitizer option, target, runtime, and diagnostic behavior for `realtime-blocking`. In compiletest terms, it is expected to fail at runtime.

## Important APIs/Data Structures
- fn `sanitizer_on`
- fn `blocking`
- fn `main`
- Attributes present: `#![feature(sanitize)]`, `#[sanitize(realtime = "nonblocking")]`, `#[sanitize(realtime = "blocking")]`.

## Control Flow
- Execution enters `main`, which is the primary runtime or diagnostic trigger for this UI test.
- The test emits text through standard I/O macros or `Write`, making output ordering and pipe behavior relevant.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Compiler flags or environment directives are part of the contract: `compile-flags: -Z sanitizer=realtime`.
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Sanitizer tests depend on target support, LLVM flags, LTO mode, and runtime availability.

## Test/Build Signals
- Compiletest directives observed: `needs-sanitizer-support`, `needs-sanitizer-realtime`, `compile-flags: -Z sanitizer=realtime`, `exec-env: RTSAN_OPTIONS=abort_on_error=0`, `run-fail`, `error-pattern: Call to blocking function`, `error-pattern: realtime_blocking::blocking`, `ignore-backends: gcc`.
- Inline diagnostic expectation markers: 0.
- Crate/item attributes influencing the build: `#![feature(sanitize)]`, `#[sanitize(realtime = "nonblocking")]`, `#[sanitize(realtime = "blocking")]`.
- Source size: 25 line(s), 511 byte(s), from the listed file only.
