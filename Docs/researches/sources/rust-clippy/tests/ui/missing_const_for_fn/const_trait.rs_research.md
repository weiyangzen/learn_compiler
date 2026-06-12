# Research: sources/rust-clippy/tests/ui/missing_const_for_fn/const_trait.rs
## Purpose
This listed Clippy UI source is a focused regression test for const trait interactions for missing-const analysis. It is 35 lines long and exercises `missing_const_for_fn` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `missing_const_for_fn`.
- Top-level functions include `method`, `cannot_be_const`, `can_be_const`, `could_be_const_but_does_not_trigger`, `main`.
- Impl blocks cover `ConstTrait for u32`, `const ConstTrait for u64`.
- The examples rely on method calls such as `method`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, const contexts so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![feature(const_trait_impl)]`
- `#![warn(clippy::missing_const_for_fn)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/missing_const_for_fn/const_trait.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 1 expected diagnostic marker(s), primarily for `missing_const_for_fn`.
- Local declaration count: 7 parsed declarations and 1 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
