# Research: sources/rust/src/tools/miri/tests/pass/panic/catch_panic.rs

## Purpose
Exercises panic, unwind, and panic-reporting behavior under Miri as a pass-mode runtime regression. The source is 120 line(s) long and contains 4 assertion site(s), 0 unsafe marker(s), 2 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `do_panic_counter`, `main`, `test`. structs: `DropTester`. impl blocks: `Drop for DropTester`. The notable runtime/API surface is raw pointer helpers; cell interior mutability; panic catching. Important call sites or helper names include `feature`, `allow`, `new`, `drop`, `with`, `set`, `do_panic_counter`, `FnOnce`, `to_string`, `get`, `do_panic`, `take_hook`, `set_hook`, `prev`, `test`, `panic_any`, `Some`, `abort`, and 8 more; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 4 assertion site(s) encode the expected result; 2 loop keyword occurrence(s) drive repeated interpreter steps; 4 explicit panic path(s) exercise unwind behavior. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::cell::Cell`, `std::panic::{AssertUnwindSafe, catch_unwind}`, `std::process`. attributes: `feature(never_type)`, `allow(unconditional_panic, non_fmt_panics)`. runtime/library surface: standard library; core library. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri panic pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
threading behavior relies on the deterministic scheduling and synchronization model Miri exposes; panic assertions can change when panic strategy, payload type, or diagnostic formatting changes; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; panic or unwind behavior follows the expected pass-mode path. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
