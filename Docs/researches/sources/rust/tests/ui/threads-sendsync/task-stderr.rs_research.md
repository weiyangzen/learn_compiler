# Research: sources/rust/tests/ui/threads-sendsync/task-stderr.rs

## Purpose
This source is a runtime pass coverage case for threading and Send/Sync, centered on `task-stderr` and thread spawning, channels, auto-trait checking, and TLS interactions. It enables `internal_output_capture`.

## Important APIs/Data Structures
- declared items include `fn main`.
- unstable features: `internal_output_capture`.
- imports/crates: `use std::sync::{Arc, Mutex};`, `use std::{io, str, thread};`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic thread spawning/joining or channel operations create the concurrency path under test.

## Dependencies
- harness directives: `needs-threads`; `needs-unwind`; `ignore-backends: gcc`.
- source imports/crates: `use std::sync::{Arc, Mutex};`; `use std::{io, str, thread};`.
- feature gates: `internal_output_capture`.

## Integration Points
- This report should be read as a leaf UI test tied to thread spawning, channels, auto-trait checking, and TLS interactions. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with `std::thread`, channels, auto traits, unwind handling, and the compiler checks that enforce `Send`/`Sync` across thread boundaries.

## Risks
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `run-pass`; `needs-threads`; `needs-unwind`; `ignore-backends: gcc`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 28 line(s); this report was generated from the listed source file only.
