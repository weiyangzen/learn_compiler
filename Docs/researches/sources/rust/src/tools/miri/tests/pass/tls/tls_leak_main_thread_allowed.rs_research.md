# Research: sources/rust/src/tools/miri/tests/pass/tls/tls_leak_main_thread_allowed.rs

## Purpose
This test checks that leaking main-thread TLS is allowed for supported thread-local mechanisms.

## Important APIs/data structures
Important APIs/data structures are `#[thread_local]` static `TLS`, `thread_local!` key `TLS_KEY`, and `Cell` state. File-local definitions include `main`, `TLS`, `TLS_KEY`.

## Control flow
Control flow starts at `main`, then calls or exercises `main`, `TLS`, `TLS_KEY`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::cell::Cell;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively.

## Test/build signals
Build/test signals are embedded in the test header: `#![feature(thread_local, cfg_target_thread_local)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
