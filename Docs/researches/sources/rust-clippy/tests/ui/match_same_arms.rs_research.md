# Research: sources/rust-clippy/tests/ui/match_same_arms.rs
## Purpose
This listed Clippy UI source is a focused regression test for match arms with identical bodies. It is 183 lines long and exercises `match_same_arms` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `match_same_arms`.
- Top-level functions include `match_same_arms`, `name`, `main`, `issue16678`, `wrapper`, `issue16698`.
- Enums: `Abc`, `CommandInfo`.
- Traits: `Foo`.
- Modules: `issue4244`.
- Impl blocks cover `CommandInfo`, `Foo for u8`, `Foo for i8`.
- Local macros include `m`, `foo`, `bar`, usually to check macro hygiene and suggestion applicability.
- The examples rely on method calls such as `to_string`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, branching and pattern matching, const contexts, macro-expanded examples so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![allow(clippy::manual_range_patterns)]`
- `#![warn(clippy::match_same_arms)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/match_same_arms.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 7 expected diagnostic marker(s), primarily for `match_same_arms`.
- Local declaration count: 16 parsed declarations and 7 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
