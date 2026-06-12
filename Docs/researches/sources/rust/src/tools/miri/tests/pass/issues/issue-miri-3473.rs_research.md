# Research: sources/rust/src/tools/miri/tests/pass/issues/issue-miri-3473.rs

## Purpose
Regression test for `issue-miri-3473`; it keeps the named Rust or Miri issue covered by a small program that must compile and execute successfully under Miri. The source is 29 line(s) long and contains 1 assertion site(s), 1 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. structs: `Node`. impl blocks: `Node`. The notable runtime/API surface is interior mutability; cell interior mutability; C representation. Important call sites or helper names include `repr`, `derive`, `value`, `into_raw`, `new`, `default`, `raw_get`, `drop`, `from_raw`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 1 assertion site(s) encode the expected result; 1 unsafe marker(s) isolate operations that Miri must validate. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::cell::UnsafeCell`. attributes: `repr(C)`, `derive(Default)`. test directives: `revisions: stack tree tree_implicit_writes`, `[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`, `[tree]compile-flags: -Zmiri-tree-borrows`. runtime/library surface: standard library; Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri issue-regression pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. The filename ties the scenario to a previously reported regression, making future failures easy to route back to that issue family. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
