# Research: sources/rust-clippy/tests/ui/manual_split_once.rs
## Purpose
This listed Clippy UI source is a focused regression test for manual `splitn`/`rsplitn` extraction patterns versus `split_once` and `rsplit_once`. It is 163 lines long and exercises `manual_split_once` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `manual_split_once`.
- Top-level functions include `main`, `_f`, `indirect`, `_msrv_1_51`, `_msrv_1_52`.
- The examples rely on method calls such as `map`, `next`, `next_tuple`, `nth`, `rsplitn`, `skip`, `splitn`, `unwrap` and associated calls such as `String::from`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::manual_split_once)]`
- `#![allow(unused, clippy::iter_skip_next, clippy::iter_nth_zero)]`
Imports/extern crates used by the examples:
- `extern crate itertools;`
- `use itertools::Itertools;`
- MSRV attributes present: `1.51`, `1.52`.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/manual_split_once.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- MSRV gates are explicitly tested, so changing stabilization thresholds can flip expected diagnostics.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 19 expected diagnostic marker(s), primarily for `manual_split_once`.
- Local declaration count: 5 parsed declarations and 19 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
