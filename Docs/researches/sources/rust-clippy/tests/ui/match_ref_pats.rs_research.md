# Research: sources/rust-clippy/tests/ui/match_ref_pats.rs
## Purpose
This listed Clippy UI source is a focused regression test for matches dominated by reference patterns that can dereference the scrutinee. It is 157 lines long and exercises `match_ref_pats`, `redundant_pattern_matching` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `match_ref_pats`, `redundant_pattern_matching`.
- Top-level functions include `ref_pats`, `get`, `ice_3719`, `issue_7740`, `never_in_match`, `main`.
- Enums: `Foo`, `FooBar`.
- Modules: `ice_3719`, `issue_7740`, `issue15378`.
- Impl blocks cover `Foo`, `FooBar`.
- Local macros include `foo_variant`, `foobar_variant`, usually to check macro hygiene and suggestion applicability.
- The examples rely on method calls such as `unwrap` and associated calls such as `Foo::get`, `FooBar::get`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, branching and pattern matching, macro-expanded examples so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::match_ref_pats)]`
- `#![allow(dead_code, unused_variables)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/match_ref_pats.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 5 expected diagnostic marker(s), primarily for `match_ref_pats`, `redundant_pattern_matching`.
- Local declaration count: 15 parsed declarations and 5 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
