# Research: sources/rust-clippy/tests/ui/match_single_binding2.rs
## Purpose
This listed Clippy UI source is a focused regression test for additional single-binding match simplification cases. It is 57 lines long and exercises `match_single_binding` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `match_single_binding`.
- Top-level functions include `main`, `size_hint`, `side_effects`.
- Structs: `AppendIter`.
- The examples rely on method calls such as `and_then`, `checked_add`, `saturating_add`, `size_hint`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers branching and pattern matching so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::match_single_binding)]`
- `#![allow(unused_variables)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/match_single_binding2.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 4 expected diagnostic marker(s), primarily for `match_single_binding`.
- Local declaration count: 4 parsed declarations and 4 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
