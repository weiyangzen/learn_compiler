# Research: sources/rust-clippy/tests/ui/map_flatten_fixable.rs
## Purpose
This listed Clippy UI source is a focused regression test for rustfix-safe `map(...).flatten()` replacements. It is 74 lines long and exercises `map_flatten` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `map_flatten`.
- Top-level functions include `main`, `option_id`, `issue8734`, `issue8878`.
- The examples rely on method calls such as `checked_add`, `collect`, `flatten`, `get`, `into_iter`, `map`, `saturating_add`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, branching and pattern matching so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
- No crate-level attributes are declared in the listed file.
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/map_flatten_fixable.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Rustfix output is important; span selection must preserve formatting, comments, and expression precedence.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 9 expected diagnostic marker(s), primarily for `map_flatten`.
- The filename/content indicates machine-applicable suggestions should be validated by rustfix where the harness enables it.
- Local declaration count: 4 parsed declarations and 9 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
