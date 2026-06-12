# Research: sources/rust/tests/ui/threads-sendsync/thread-local-extern-static.rs

## Purpose
This source is a runtime pass coverage case for thread-local storage, centered on `thread-local-extern-static` and the thread-local attribute, TLS initialization, and destructor behavior. It enables `cfg_target_thread_local`.

## Important APIs/Data Structures
- declared items include `static FOO`, `fn main`, `fn main`.
- unstable features: `cfg_target_thread_local`.
- notable attributes: `#[cfg(target_thread_local)]`, `#[thread_local]`, `#[cfg(not(target_thread_local))]`.
- imports/crates: `extern crate thread_local_extern_static;`, `use std::cell::Cell;`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic TLS declarations or `thread_local!` accessors exercise initialization, access, or drop order.

## Dependencies
- harness directives: `ignore-windows FIXME(134939): thread_local + no_mangle doesn't work on Windows`; `aux-build:thread-local-extern-static.rs`.
- source imports/crates: `extern crate thread_local_extern_static;`; `use std::cell::Cell;`.
- feature gates: `cfg_target_thread_local`.

## Integration Points
- This report should be read as a leaf UI test tied to the thread-local attribute, TLS initialization, and destructor behavior. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with target TLS lowering, standard thread APIs, and destructor/access rules for thread-local state.

## Risks
- TLS support varies across targets, so initialization/destructor changes can expose target-specific failures.
- auxiliary crate build order and crate metadata must remain aligned with the main test.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `run-pass`; `ignore-windows FIXME(134939): thread_local + no_mangle doesn't work on Windows`; `aux-build:thread-local-extern-static.rs`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 28 line(s); this report was generated from the listed source file only.
