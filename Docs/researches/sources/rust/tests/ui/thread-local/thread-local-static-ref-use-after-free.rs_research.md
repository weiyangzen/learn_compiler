# Research: sources/rust/tests/ui/thread-local/thread-local-static-ref-use-after-free.rs

## Purpose
This source is a successful type-check/build coverage case for thread-local storage, centered on `thread-local-static-ref-use-after-free` and the thread-local attribute, TLS initialization, and destructor behavior. It enables `thread_local`.

## Important APIs/Data Structures
- declared items include `static FOO`, `fn bar`, `fn foo`, `fn main`.
- unstable features: `thread_local`.
- notable attributes: `#[thread_local]`.
- imports/crates: `use std::sync::atomic::{AtomicUsize, Ordering};`, `use std::thread;`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic thread spawning/joining or channel operations create the concurrency path under test TLS declarations or `thread_local!` accessors exercise initialization, access, or drop order.

## Dependencies
- harness directives: `edition:2021`.
- source imports/crates: `use std::sync::atomic::{AtomicUsize, Ordering};`; `use std::thread;`.
- feature gates: `thread_local`.

## Integration Points
- This report should be read as a leaf UI test tied to the thread-local attribute, TLS initialization, and destructor behavior. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with target TLS lowering, standard thread APIs, and destructor/access rules for thread-local state.

## Risks
- scheduler timing and platform threading behavior can make runtime tests flaky if assertions rely on ordering.
- TLS support varies across targets, so initialization/destructor changes can expose target-specific failures.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `check-pass`; `known-bug: #49682`; `edition:2021`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 46 line(s); this report was generated from the listed source file only.
