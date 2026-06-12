# Research: sources/rust-clippy/tests/ui/match_single_binding.rs
## Purpose
This listed Clippy UI source is a focused regression test for single-binding matches that can be simplified. It is 425 lines long and exercises `match_single_binding` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `match_single_binding`.
- Top-level functions include `coords`, `main`, `issue_8723`, `side_effects`, `issue_9575`, `issue_9725`, `issue_10447`, `issue14634`, and 8 more.
- Structs: `Point`, `AnnoConstWOBlock`, `AnnoConstWBlock`, `Foo`.
- Modules: `issue14991`, `issue15018`.
- Impl blocks cover `Foo`.
- Local macros include `foo`, `id`, usually to check macro hygiene and suggestion applicability.
- The examples rely on method calls such as `iter`, `map`, `method`, `split_at`, `unwrap`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers branching and pattern matching, macro-expanded examples so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::match_single_binding)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/match_single_binding.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 46 expected diagnostic marker(s), primarily for `match_single_binding`.
- Local declaration count: 25 parsed declarations and 46 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
