# Research: sources/rust/src/tools/miri/tests/pass/tls/tls_static.rs

## Purpose
This test validates `#[thread_local]` statics, mutable TLS statics, readonly statics, and pointer provenance under strict provenance.

## Important APIs/data structures
Important APIs/data structures include TLS statics `A`, `B`, `C`, `READ_ONLY`, `get_a_ptr`, raw `addr_of_mut!`, and a `Sender` helper for thread movement. File-local definitions include `A`, `B`, `C`, `READ_ONLY`, `get_a_ptr`, `Sender`, `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `A`, `B`, `C`, `READ_ONLY`, `get_a_ptr`, `Sender`, `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::ptr::addr_of_mut;`, `use std::thread;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@revisions: stack tree tree_implicit_writes`, `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`, `//@[tree]compile-flags: -Zmiri-tree-borrows`, `//@compile-flags: -Zmiri-strict-provenance`, `#![allow(static_mut_refs)]`, `#![feature(thread_local)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
