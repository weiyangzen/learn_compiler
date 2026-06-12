# Research: sources/rust/src/tools/miri/tests/pass/shims/sleep_long.rs

## Purpose
Exercises Miri time and sleep shims through standard-library clock or duration APIs. The source is 17 line(s) long and contains 1 assertion site(s), 0 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. The notable runtime/API surface is thread spawning; duration arithmetic. Important call sites or helper names include `new`, `clone`, `spawn`, `sleep`, `lock`, `unwrap`, `from_millis`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 1 assertion site(s) encode the expected result; spawned work joins back into the main test thread. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::sync::{Arc, Mutex}`, `std::thread`, `std::time::Duration`. no crate-level feature gate is visible in the file. test directives: `compile-flags: -Zmiri-ignore-leaks -Zmiri-disable-isolation`. runtime/library surface: standard library; Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri shim pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. It also connects standard-library calls to Miri shim implementations rather than the host process directly. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
threading behavior relies on the deterministic scheduling and synchronization model Miri exposes. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; shimmed standard-library calls complete without unsupported-operation diagnostics. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
