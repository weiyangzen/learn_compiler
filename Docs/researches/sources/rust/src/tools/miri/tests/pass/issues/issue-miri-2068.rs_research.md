# Research: sources/rust/src/tools/miri/tests/pass/issues/issue-miri-2068.rs

## Purpose
Regression test for `issue-miri-2068`; it keeps the named Rust or Miri issue covered by a small program that must compile and execute successfully under Miri. The source is 37 line(s) long and contains 0 assertion site(s), 0 unsafe marker(s), 2 loop keyword occurrence(s), and 1 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `fuzzing_block_on`, `main`. structs: `LastFuture`. impl blocks: `Future for LastFuture<S>`. The notable runtime/API surface is async state machines; await points; pinning. Important call sites or helper names include `pin`, `from_waker`, `noop`, `as_mut`, `poll`, `Ready`, `fuzzing_block_on`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 2 loop keyword occurrence(s) drive repeated interpreter steps; 1 match expression(s) cover pattern or enum-sensitive control flow; async state crosses await boundaries before the final checks. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::future::Future`, `std::pin::Pin`, `std::task::{Context, Poll, Waker}`. no crate-level feature gate is visible in the file. runtime/library surface: standard library. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri issue-regression pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. The filename ties the scenario to a previously reported regression, making future failures easy to route back to that issue family. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
future compiler or standard-library changes could alter the exact behavior this regression captures even if the source remains small. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
the program compiles and exits successfully under Miri. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
