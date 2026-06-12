# Research: sources/rust/src/tools/miri/tests/utils/mod.rs

## Purpose
This standard utility module re-exports and supplements Miri test helpers, including provenance GC and nondeterminism checks.

## Important APIs/data structures
Important APIs are module inclusions for `fs`, `io`, `miri_extern`, macro exports, `run_provenance_gc`, `check_all_outcomes`, and `check_nondet`. File-local definitions include `run_provenance_gc`, `check_all_outcomes`, `check_nondet`.

## Control flow
Control flow is helper-oriented: tests call into `run_provenance_gc`, `check_all_outcomes`, `check_nondet`, which perform small filesystem, IO, libc, Miri-extern, or nondeterminism operations and return results to the caller.

## Dependencies
Direct dependencies include `mod macros;`, `mod fs;`, `mod io;`, `mod miri_extern;`, `use std::collections::HashSet;`.

## Integration points
Integration point is Miri tests that import `tests/utils` directly or through `mod utils`; these helpers abstract unstable Miri externs and platform APIs.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively.

## Test/build signals
Build/test signals are embedded in the test header: `#![allow(dead_code)]`, `#![allow(unused_imports)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
