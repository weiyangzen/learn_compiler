# Research: sources/rust/src/tools/miri/tests/utils/genmc.rs

## Purpose
This utility module wraps pthread operations for GenMC-style concurrency tests.

## Important APIs/data structures
Important APIs include `spawn_pthread`, `spawn_pthread_closure`, `thread_func`, join helpers, `pthread_t`, `pthread_attr_t`, `c_void`, and `libc` calls. File-local definitions include `spawn_pthread`, `spawn_pthread_closure`, `thread_func`, `join_pthread`, `spawn_pthreads_no_params`, `join_pthreads`.

## Control flow
Control flow is helper-oriented: tests call into `spawn_pthread`, `spawn_pthread_closure`, `thread_func`, `join_pthread`, `spawn_pthreads_no_params`, `join_pthreads`, which perform small filesystem, IO, libc, Miri-extern, or nondeterminism operations and return results to the caller.

## Dependencies
Direct dependencies include `use std::ffi::c_void;`, `use libc::{self, pthread_attr_t, pthread_t};`.

## Integration points
Integration point is Miri tests that import `tests/utils` directly or through `mod utils`; these helpers abstract unstable Miri externs and platform APIs.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively.

## Test/build signals
Build/test signals are embedded in the test header: `#![allow(unused)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
