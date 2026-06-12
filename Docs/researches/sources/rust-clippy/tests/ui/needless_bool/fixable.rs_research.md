# Research: sources/rust-clippy/tests/ui/needless_bool/fixable.rs
## Purpose
This listed Clippy UI source is a focused regression test for rustfix-safe needless boolean simplifications. It is 245 lines long and exercises `needless_bool`, `bool_comparison` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `needless_bool`, `bool_comparison`.
- Top-level functions include `trigger`, `main`, `bool_ret3`, `bool_ret4`, `bool_ret5`, `bool_ret6`, `needless_bool`, `needless_bool2`, and 7 more.
- Structs: `Trigger`.
- Impl blocks cover `Trigger`.
- Local macros include `bool_comparison_trigger`, `test_expr`, usually to check macro hygiene and suggestion applicability.
- The examples rely on method calls such as `then`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers branching and pattern matching, unsafe blocks or unsafe functions, macro-expanded examples so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::needless_bool)]`
Imports/extern crates used by the examples:
- `use std::cell::Cell;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/needless_bool/fixable.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Rustfix output is important; span selection must preserve formatting, comments, and expression precedence.
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Unsafe-code examples make type preservation and diagnostic span precision especially important.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 25 expected diagnostic marker(s), primarily for `needless_bool`, `bool_comparison`.
- The filename/content indicates machine-applicable suggestions should be validated by rustfix where the harness enables it.
- Local declaration count: 19 parsed declarations and 25 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
