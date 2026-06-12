# Research: sources/rust/src/tools/miri/tests/pass/tls/tls_macro_drop.rs

## Purpose
This large TLS pass test validates destructor order, nested TLS initialization during destruction, blocking behavior, and cross-thread coordination for `thread_local!`.

## Important APIs/data structures
Important structures include `TestCell`, `JoinCell`, `Foo`, `Bar`, `TlDrop`, thread-local keys `A`, `B`, `TL_DROP`, atomics, mutex/condvar rendezvous, and destructor implementations. File-local definitions include `check_destructors`, `TestCell`, `drop`, `A`, `A_CONST`, `check_blocking`, `JoinCell`, `B`, `check_tls_init_in_dtor`, `Bar`, `Foo`, `join_orders_after_tls_destructors`, `FRESH`, `THREAD2_LAUNCHED`, `THREAD1_WAITING`, `MAIN_THREAD_RENDEZVOUS`, `THREAD2_JOINED`, `SYNC_STATE`, and others.

## Control flow
Control flow starts at `main`, then calls or exercises `check_destructors`, `TestCell`, `drop`, `A`, `A_CONST`, `check_blocking`, `JoinCell`, `B`, `check_tls_init_in_dtor`, `Bar`, `Foo`, `join_orders_after_tls_destructors`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::cell::RefCell;`, `use std::thread;`, `use std::sync::atomic::{AtomicU8, Ordering};`, `use std::cell::UnsafeCell;`, `use std::sync::{Arc, Condvar, Mutex};`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@revisions: stack tree tree_implicit_writes`, `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`, `//@[tree]compile-flags: -Zmiri-tree-borrows`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
