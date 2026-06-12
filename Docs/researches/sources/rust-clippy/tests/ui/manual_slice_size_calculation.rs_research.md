# Research: sources/rust-clippy/tests/ui/manual_slice_size_calculation.rs
## Purpose
This listed Clippy UI source is a focused regression test for slice byte-size expressions such as `len() * size_of::<T>()` versus `size_of_val`. It is 85 lines long and exercises `manual_slice_size_calculation` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `manual_slice_size_calculation`.
- Top-level functions include `main`, `const_ok`, `const_before_msrv`, `issue_14802`, `get_len`.
- Structs: `IcedSlice`.
- Impl blocks cover `IcedSlice`.
- The examples rely on method calls such as `as_slice`, `len`, `partition_point`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers const contexts so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![allow(unused)]`
- `#![warn(clippy::manual_slice_size_calculation)]`
Harness directives declared in the file:
- `//@aux-build:proc_macros.rs`
Imports/extern crates used by the examples:
- `extern crate proc_macros;`
- `use core::mem::{align_of, size_of};`
- `use proc_macros::external;`
- MSRV attributes present: `1.84`, `1.85`.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/manual_slice_size_calculation.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- MSRV gates are explicitly tested, so changing stabilization thresholds can flip expected diagnostics.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@aux-build:proc_macros.rs`
- Inline `//~` annotations assert 11 expected diagnostic marker(s), primarily for `manual_slice_size_calculation`.
- Local declaration count: 7 parsed declarations and 11 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
