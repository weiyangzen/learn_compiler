# Research: sources/rust/src/tools/miri/tests/pass/pattern-types.rs

## Purpose
General Miri pass-mode regression for Rust language or standard-library behavior. The source is 18 line(s) long and contains 0 assertion site(s), 1 unsafe marker(s), 1 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. structs: `NonNull`. traits: `Trait`. impl blocks: `Trait for ()`. The notable runtime/API surface is transmutation. Important call sites or helper names include `feature`, `allow`, `pattern_type`, `transmute`, `mut`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 1 unsafe marker(s) isolate operations that Miri must validate; 1 loop keyword occurrence(s) drive repeated interpreter steps. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::marker::PointeeSized`, `std::mem::transmute`. attributes: `feature(pattern_types, pattern_type_macro, sized_hierarchy)`, `allow(dead_code)`. runtime/library surface: standard library. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri general pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; layout and initialization assumptions must continue to match Rust validity rules. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
the program compiles and exits successfully under Miri; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
