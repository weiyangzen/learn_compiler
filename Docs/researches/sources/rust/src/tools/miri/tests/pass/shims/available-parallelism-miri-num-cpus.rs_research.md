# Research: sources/rust/src/tools/miri/tests/pass/shims/available-parallelism-miri-num-cpus.rs

## Purpose
Exercises a Miri host/platform shim used by interpreted standard-library calls. The source is 8 line(s) long and contains 1 assertion site(s), 0 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. The notable runtime/API surface is parallelism query. Important call sites or helper names include `available_parallelism`, `unwrap`, `new`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 1 assertion site(s) encode the expected result. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::num::NonZero`, `std::thread::available_parallelism`. no crate-level feature gate is visible in the file. test directives: `compile-flags: -Zmiri-num-cpus=1024`. runtime/library surface: standard library; Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri shim pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. It also connects standard-library calls to Miri shim implementations rather than the host process directly. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
threading behavior relies on the deterministic scheduling and synchronization model Miri exposes. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; shimmed standard-library calls complete without unsupported-operation diagnostics. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
