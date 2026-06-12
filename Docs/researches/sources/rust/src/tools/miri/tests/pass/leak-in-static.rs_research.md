# Research: sources/rust/src/tools/miri/tests/pass/leak-in-static.rs

## Purpose
General Miri pass-mode regression for Rust language or standard-library behavior. The source is 21 line(s) long and contains 0 assertion site(s), 1 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. statics/constants: `LEAKER`. The notable runtime/API surface is raw pointer helpers; heap allocation; vector allocation. Important call sites or helper names include `Some`, `new`, `null_mut`, `store`, `into_raw`, `swap`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 1 unsafe marker(s) isolate operations that Miri must validate. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::ptr`, `std::sync::atomic::{AtomicPtr, Ordering}`. no crate-level feature gate is visible in the file. runtime/library surface: standard library. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri general pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
the program compiles and exits successfully under Miri; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
