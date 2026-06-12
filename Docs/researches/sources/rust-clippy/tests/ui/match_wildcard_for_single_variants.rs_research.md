# Research: sources/rust-clippy/tests/ui/match_wildcard_for_single_variants.rs
## Purpose
This listed Clippy UI source is a focused regression test for wildcard arms used when only single enum variants remain. It is 164 lines long and exercises `match_wildcard_for_single_variants` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `match_wildcard_for_single_variants`.
- Top-level functions include `f`, `main`, `test`.
- Enums: `Foo`, `Color`, `Bar`, `Enum`.
- Modules: `issue9993`.
- Impl blocks cover `Color`.
- The examples rely on associated calls such as `C::Rgb`, `Color::Rgb`, `Foo::A`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers branching and pattern matching so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::match_wildcard_for_single_variants)]`
- `#![allow(dead_code)]`
Imports/extern crates used by the examples:
- `use self::Color as C;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/match_wildcard_for_single_variants.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 10 expected diagnostic marker(s), primarily for `match_wildcard_for_single_variants`.
- Local declaration count: 9 parsed declarations and 10 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
