# Research: sources/rust-clippy/tests/ui/needless_borrow_pat.rs
## Purpose
This listed Clippy UI source is a focused regression test for pattern forms that borrow references needlessly. It is 167 lines long and exercises `needless_borrow` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `needless_borrow`.
- Top-level functions include `f1`, `main`, `f2`, `f`.
- Structs: `S`.
- Enums: `E`, `Foo`.
- Traits: `T1`.
- Impl blocks cover `T1 for S`.
- Local macros include `m1`, `m3`, `if_chain`, usually to check macro hygiene and suggestion applicability.
- The examples rely on method calls such as `clone` and associated calls such as `E::A`, `E::B`, `String::new`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, branching and pattern matching, macro-expanded examples so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::needless_borrow)]`
- `#![allow(clippy::needless_borrowed_reference, clippy::explicit_auto_deref)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/needless_borrow_pat.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 12 expected diagnostic marker(s), primarily for `needless_borrow`.
- Local declaration count: 12 parsed declarations and 12 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
