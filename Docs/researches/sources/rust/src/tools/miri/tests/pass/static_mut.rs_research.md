# Research: sources/rust/src/tools/miri/tests/pass/static_mut.rs

## Purpose
This pass test exercises direct and address-only access to `static mut` values.

## Important APIs/data structures
Important structures are `FOO`, `BAR`, `Foo`, and `addr_of!` usage that avoids forming references where raw access is intended. File-local definitions include `FOO`, `BAR`, `Foo`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `FOO`, `BAR`, `Foo`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::ptr::addr_of;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively.

## Test/build signals
Build/test signals are embedded in the test header: `#![allow(static_mut_refs)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
