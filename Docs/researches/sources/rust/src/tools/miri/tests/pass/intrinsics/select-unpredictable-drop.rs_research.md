# Research: sources/rust/src/tools/miri/tests/pass/intrinsics/select-unpredictable-drop.rs

## Purpose
Covers the unpredictable select intrinsic when selected values have destructor behavior, so branch choice and dropping remain well-defined for the test. The source is 19 line(s) long and contains 2 assertion site(s), 0 unsafe marker(s), 1 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. structs: `TraceDrop`. impl blocks: `Drop for TraceDrop<'a>`. The notable runtime/API surface is unstable intrinsic imports; cell interior mutability. Important call sites or helper names include `feature`, `let`, `new`, `select_unpredictable`, `TraceDrop`, `get`, `drop`, `set`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 2 assertion site(s) encode the expected result; 1 loop keyword occurrence(s) drive repeated interpreter steps. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::cell::Cell`, `std::intrinsics::select_unpredictable`. attributes: `feature(core_intrinsics)`. runtime/library surface: standard library. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri intrinsic pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. It connects rustc intrinsic lowering to the corresponding Miri intrinsic implementation. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
future compiler or standard-library changes could alter the exact behavior this regression captures even if the source remains small. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
