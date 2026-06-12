# Research: sources/rust/src/tools/miri/tests/pass/issues/issue-36278-prefix-nesting.rs

## Purpose
Regression test for `issue-36278-prefix-nesting`; it keeps the named Rust or Miri issue covered by a small program that must compile and execute successfully under Miri. The source is 22 line(s) long and contains 3 assertion site(s), 0 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. structs: `P`. type aliases: `Ack`. statics/constants: `SZ`. The notable runtime/API surface is heap allocation. Important call sites or helper names include `allow`, `new`, `P`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 3 assertion site(s) encode the expected result. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::mem`. attributes: `allow(dead_code)`. runtime/library surface: standard library. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri issue-regression pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. The filename ties the scenario to a previously reported regression, making future failures easy to route back to that issue family. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
future compiler or standard-library changes could alter the exact behavior this regression captures even if the source remains small. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
