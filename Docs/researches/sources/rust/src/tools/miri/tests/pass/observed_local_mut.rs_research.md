# Research: sources/rust/src/tools/miri/tests/pass/observed_local_mut.rs

## Purpose
General Miri pass-mode regression for Rust language or standard-library behavior. The source is 24 line(s) long and contains 2 assertion site(s), 2 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. The notable runtime/API surface is cell interior mutability. Important call sites or helper names include `this`, `behaviour`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 2 assertion site(s) encode the expected result; 2 unsafe marker(s) isolate operations that Miri must validate. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
no explicit `use` imports beyond the prelude. no crate-level feature gate is visible in the file. test directives: `compile-flags: -Zmiri-disable-stacked-borrows`, `only surface the bug described by the above commit if `Cell<i32>` on the stack got represented`. runtime/library surface: Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri general pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
