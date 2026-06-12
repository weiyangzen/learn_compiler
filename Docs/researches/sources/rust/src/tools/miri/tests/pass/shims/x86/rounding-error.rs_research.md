# Research: sources/rust/src/tools/miri/tests/pass/shims/x86/rounding-error.rs

## Purpose
This pass test probes x86 SIMD rounding behavior across a set of values where host and shim rounding can diverge.

## Important APIs/data structures
Important APIs are `_mm_set_ps`, `_mm_round_ps`, `_MM_FROUND_*` constants, and a `HashSet` used to compare rounded lane results. File-local definitions include `main`.

## Control flow
Control flow starts at `main`, then calls or exercises `main`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::arch::x86::*;`, `use std::arch::x86_64::*;`, `use std::collections::HashSet;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; target-specific flags and cfgs must remain aligned with the intended architecture.

## Test/build signals
Build/test signals are embedded in the test header: `//@only-target: x86_64 i686`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
