# Research: sources/rust/tests/ui/threads-sendsync/recursive-thread-spawn.rs

## Purpose
This source is a successful type-check/build coverage case for threading and Send/Sync, centered on `recursive-thread-spawn` and thread spawning, channels, auto-trait checking, and TLS interactions.

## Important APIs/Data Structures
- declared items include `static GENERATIONS`, `fn spawn`, `fn child_no`, `fn main`.
- imports/crates: `use std::thread::Builder;`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic thread spawning/joining or channel operations create the concurrency path under test.

## Dependencies
- source imports/crates: `use std::thread::Builder;`.

## Integration Points
- This report should be read as a leaf UI test tied to thread spawning, channels, auto-trait checking, and TLS interactions. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with `std::thread`, channels, auto traits, unwind handling, and the compiler checks that enforce `Send`/`Sync` across thread boundaries.

## Risks
- the main risk is accidental broadening or narrowing of the compiler behavior that the small UI case isolates.

## Test/Build Signals
- UI directives/signals: `check-pass`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 21 line(s); this report was generated from the listed source file only.
