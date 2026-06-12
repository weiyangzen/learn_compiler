# Research: sources/rust-clippy/tests/ui/missing_asserts_for_indexing_unfixable.rs
## Purpose
This listed Clippy UI source is a focused regression test for unfixable assertion/indexing safety cases. It is 89 lines long and exercises `missing_asserts_for_indexing` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `missing_asserts_for_indexing`.
- Top-level functions include `sum`, `subslice`, `variables`, `index_different_slices`, `index_different_slices2`, `index_struct_field`, `index_struct_different_fields`, `shadowing`, and 4 more.
- Structs: `Foo`.
- The examples rely on method calls such as `len`, `push`, `windows` and associated calls such as `Vec::new`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, branching and pattern matching so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![allow(unused)]`
- `#![warn(clippy::missing_asserts_for_indexing)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/missing_asserts_for_indexing_unfixable.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Suggestion applicability is part of the test surface; some diagnostics are intentionally not rustfix-applied.
- Rustfix output is important; span selection must preserve formatting, comments, and expression precedence.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 10 expected diagnostic marker(s), primarily for `missing_asserts_for_indexing`.
- The filename/content indicates machine-applicable suggestions should be validated by rustfix where the harness enables it.
- Local declaration count: 13 parsed declarations and 10 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
