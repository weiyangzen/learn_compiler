# Research: sources/rust/src/tools/miri/tests/pass/both_borrows/2phase.rs

## Purpose
Exercises two-phase borrows, raw-pointer interactions, overlapping borrows, and `AddAssign` behavior under stacked/tree borrows revisions.

## Important APIs/Data Structures
- Entry points and helpers: `two_phase1`, `two_phase2`, `two_phase3`, `two_phase_raw`, `two_phase_overlapping1`, `two_phase_overlapping2`, `main`.
- Local data structures: `S`.
- Important called APIs: `std/core::ops::AddAssign`.

## Control Flow
`main` drives the scenario by invoking `two_phase1`, `two_phase2`, `two_phase3`, `two_phase_raw`, `two_phase_overlapping1`, `two_phase_overlapping2`. Each helper sets up its local objects, performs the shim/library operation under test, and uses assertions or errno checks to validate the result.

## Dependencies
- Test directives: `//@revisions: stack tree tree_implicit_writes`; `//@[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`; `//@[tree]compile-flags: -Zmiri-tree-borrows`.
- The file is mostly self-contained and relies on the Rust standard/core library plus APIs referenced directly in expressions.

## Integration Points
- This is a Miri borrow-model pass test and integrates with the compiletest-style Miri test harness through its `//@` directives and runtime assertions.
- It is also tied to stacked-borrows/tree-borrows revision coverage.

## Risks
- The file is targeted at borrow-stack state transitions; implicit writes and raw borrow activation are the sensitive areas.
- The source uses `unsafe` blocks or FFI pointers, so pointer validity, initialization, and cleanup are part of the tested contract.

## Test/Build Signals
- Primary pass signal: the file should compile and run to completion under Miri with all `assert!`/`assert_eq!` checks satisfied.
- Build/target signal: the harness must honor the listed ignore/only/revision/compile flags exactly, because many expectations are platform- or configuration-specific.
