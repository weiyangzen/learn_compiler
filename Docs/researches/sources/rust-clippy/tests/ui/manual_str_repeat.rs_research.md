# Research: sources/rust-clippy/tests/ui/manual_str_repeat.rs
## Purpose
This listed Clippy UI source is a focused regression test for `repeat(...).take(...).collect::<String>()` patterns versus string repetition APIs. It is 74 lines long and exercises `manual_str_repeat` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `manual_str_repeat`.
- Top-level functions include `main`, `from_iter`, `_msrv_1_15`, `_msrv_1_16`.
- Structs: `S`.
- Impl blocks cover `FromIterator<Box<S>> for String`.
- Local macros include `m`, `repeat_m`, usually to check macro hygiene and suggestion applicability.
- The examples rely on method calls such as `collect`, `take`, `to_owned` and associated calls such as `Box::from`, `Box::new`, `Cow::Borrowed`, `Self::new`, `std::iter::repeat`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, macro-expanded examples so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![allow(non_local_definitions, clippy::manual_repeat_n)]`
- `#![warn(clippy::manual_str_repeat)]`
Imports/extern crates used by the examples:
- `use std::borrow::Cow;`
- `use std::iter::repeat;`
- MSRV attributes present: `1.15`, `1.16`.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/manual_str_repeat.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- MSRV gates are explicitly tested, so changing stabilization thresholds can flip expected diagnostics.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 10 expected diagnostic marker(s), primarily for `manual_str_repeat`.
- Local declaration count: 8 parsed declarations and 10 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
