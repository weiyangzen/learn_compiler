# Research: sources/rust/src/tools/miri/tests/pass/stacked_borrows/stacked-borrows.rs

## Purpose
This pass test collects basic Stacked Borrows behaviors that must remain accepted, including raw pointer uses and two-phase borrow patterns.

## Important APIs/data structures
Important APIs and data structures include `mut_raw_mut2`, `two_phase_aliasing_violation`, `Foo::add`, mutable references, and raw pointers. File-local definitions include `main`, `mut_raw_mut2`, `two_phase_aliasing_violation`, `Foo`, `add`.

## Control flow
Control flow starts at `main`, then calls or exercises `main`, `mut_raw_mut2`, `two_phase_aliasing_violation`, `Foo`, `add`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
The file has no notable external imports; it relies primarily on core language constructs and the surrounding test harness.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; provenance and borrow-model options are part of the contract, not incidental configuration.

## Test/build signals
Build/test signals are embedded in the test header: `//@compile-flags: -Zmir-opt-level=0`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
