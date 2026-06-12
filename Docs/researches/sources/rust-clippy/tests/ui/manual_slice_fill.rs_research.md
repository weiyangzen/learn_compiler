# Research: sources/rust-clippy/tests/ui/manual_slice_fill.rs
## Purpose
This listed Clippy UI source is a focused regression test for loops that assign the same value to every slice element versus slice `fill`. It is 175 lines long and exercises `manual_slice_fill` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `manual_slice_fill`.
- Top-level functions include `num`, `should_lint`, `should_not_lint`, `issue_14192`, `issue14189`, `len`, `is_empty`, `index`, and 1 more.
- Structs: `NoClone`, `ZipList`.
- Modules: `issue14685`.
- Impl blocks cover `ZipList<T>`, `Index<usize> for ZipList<T>`, `IndexMut<usize> for ZipList<T>`.
- Local macros include `assign_element`, `assign_element_2`, usually to check macro hygiene and suggestion applicability.
- The examples rely on method calls such as `len` and associated calls such as `Vec::with_capacity`.

## Control Flow
The file is organized as independent functions/modules rather than a runtime scenario; the UI harness compiles it and checks diagnostics statically. It deliberately covers loop constructs, macro-expanded examples so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::manual_slice_fill)]`
- `#![allow(clippy::needless_range_loop, clippy::useless_vec)]`
Imports/extern crates used by the examples:
- `use std::ops::{Index, IndexMut};`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/manual_slice_fill.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 4 expected diagnostic marker(s), primarily for `manual_slice_fill`.
- Local declaration count: 17 parsed declarations and 4 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
