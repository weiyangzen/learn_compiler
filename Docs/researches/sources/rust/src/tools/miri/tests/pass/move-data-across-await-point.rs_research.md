# Research: sources/rust/src/tools/miri/tests/pass/move-data-across-await-point.rs

## Purpose
Exercises move semantics, including argument moves, await boundaries, or movement of uninitialized values under Miri. The source is 72 line(s) long and contains 4 assertion site(s), 4 unsafe marker(s), 1 loop keyword occurrence(s), and 1 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `data_moved_async`, `data_moved`, `run_fut`, `main`. The notable runtime/API surface is raw pointer helpers; mutable raw address-of macro; vector allocation; async state machines; await points. Important call sites or helper names include `data_moved_async`, `helper`, `addr_of_mut`, `Vec`, `write`, `drop_in_place`, `data_moved`, `from_waker`, `noop`, `pin`, `as_mut`, `poll`, `Ready`, `run_fut`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 4 assertion site(s) encode the expected result; 4 unsafe marker(s) isolate operations that Miri must validate; 1 loop keyword occurrence(s) drive repeated interpreter steps; 1 match expression(s) cover pattern or enum-sensitive control flow; async state crosses await boundaries before the final checks. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::future::Future`, `std::ptr`. no crate-level feature gate is visible in the file. runtime/library surface: standard library. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri general pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
