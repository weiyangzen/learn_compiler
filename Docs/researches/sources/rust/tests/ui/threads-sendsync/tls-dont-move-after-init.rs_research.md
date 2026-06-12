# Research: sources/rust/tests/ui/threads-sendsync/tls-dont-move-after-init.rs

## Purpose
This source is a runtime pass coverage case for threading and Send/Sync, centered on `tls-dont-move-after-init` and thread spawning, channels, auto-trait checking, and TLS interactions.

## Important APIs/Data Structures
- declared items include `struct Foo`, `impl Foo`, `fn touch`, `impl Drop`, `fn drop`, `fn main`.
- notable attributes: `#[derive(Default)]`.
- imports/crates: `use std::cell::Cell;`, `use std::thread;`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic thread spawning/joining or channel operations create the concurrency path under test TLS declarations or `thread_local!` accessors exercise initialization, access, or drop order const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases.

## Dependencies
- harness directives: `needs-threads`.
- source imports/crates: `use std::cell::Cell;`; `use std::thread;`.

## Integration Points
- This report should be read as a leaf UI test tied to thread spawning, channels, auto-trait checking, and TLS interactions. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with target TLS lowering, standard thread APIs, and destructor/access rules for thread-local state.

## Risks
- scheduler timing and platform threading behavior can make runtime tests flaky if assertions rely on ordering.
- TLS support varies across targets, so initialization/destructor changes can expose target-specific failures.

## Test/Build Signals
- UI directives/signals: `run-pass`; `needs-threads`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 37 line(s); this report was generated from the listed source file only.
