# Research: sources/rust/src/tools/miri/tests/pass/panic/nested_panic_caught.rs

## Purpose
Exercises panic, unwind, and panic-reporting behavior under Miri as a pass-mode runtime regression. The source is 25 line(s) long and contains 1 assertion site(s), 0 unsafe marker(s), 1 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `double`, `main`. The notable runtime/API surface is panic catching. Important call sites or helper names include `double`, `drop`, `catch_unwind`, `is_err`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 1 assertion site(s) encode the expected result; 1 loop keyword occurrence(s) drive repeated interpreter steps; 2 explicit panic path(s) exercise unwind behavior. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::panic::catch_unwind`. no crate-level feature gate is visible in the file. test directives: `normalize-stderr-test: "\| +\^+" -> "| ^"`, `normalize-stderr-test: "\n +[0-9]+:[^\n]+" -> ""`, `normalize-stderr-test: "\n +at [^\n]+" -> ""`. runtime/library surface: standard library. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri panic pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
panic assertions can change when panic strategy, payload type, or diagnostic formatting changes. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; panic or unwind behavior follows the expected pass-mode path. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
