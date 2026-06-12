# Research: sources/rust/src/tools/miri/tests/pass/issues/issue-miri-1050-2.rs

## Purpose
Regression test for `issue-miri-1050-2`; it keeps the named Rust or Miri issue covered by a small program that must compile and execute successfully under Miri. The source is 12 line(s) long and contains 0 assertion site(s), 1 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. The notable runtime/API surface is raw pointer helpers. Important call sites or helper names include `dangling`, `forget`, `from_raw`, `as_ptr`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 1 unsafe marker(s) isolate operations that Miri must validate. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::ptr::NonNull`. no crate-level feature gate is visible in the file. test directives: `compile-flags: -Zmiri-disable-validation`. runtime/library surface: standard library; Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri issue-regression pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. The filename ties the scenario to a previously reported regression, making future failures easy to route back to that issue family. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
the program compiles and exits successfully under Miri; compiletest honors the listed directives and flags; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
