# Research: sources/rust/src/tools/miri/tests/pass/rc.rs

## Purpose
General Miri pass-mode regression for Rust language or standard-library behavior. The source is 157 line(s) long and contains 18 assertion site(s), 10 unsafe marker(s), 1 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `rc_refcell`, `rc_cell`, `rc_refcell2`, `rc_raw`, `arc`, `check_unique_rc`, `rc_from`, `rc_fat_ptr_eq`, `weak_into_raw`, `weak_from_raw`, and 3 more. The notable runtime/API surface is runtime borrow checking; heap allocation; reference counting; atomic reference counting. Important call sites or helper names include `feature`, `allow`, `rc_refcell`, `new`, `clone`, `borrow_mut`, `borrow`, `rc_cell`, `get`, `set`, `rc_refcell2`, `rc_raw`, `into_raw`, `from_raw`, `ptr_eq`, `drop`, `try_unwrap`, `is_ok`, and 25 more; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 18 assertion site(s) encode the expected result; 10 unsafe marker(s) isolate operations that Miri must validate; 1 loop keyword occurrence(s) drive repeated interpreter steps. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::cell::{Cell, RefCell}`, `std::fmt::Debug`, `std::rc::{Rc, Weak}`, `std::sync::{Arc, Weak as ArcWeak}`. attributes: `feature(get_mut_unchecked)`, `allow(ambiguous_wide_pointer_comparisons)`. test directives: `revisions: stack tree tree_implicit_writes`, `[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`, `[tree]compile-flags: -Zmiri-tree-borrows`, `compile-flags: -Zmiri-strict-provenance`. runtime/library surface: standard library; Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri general pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
