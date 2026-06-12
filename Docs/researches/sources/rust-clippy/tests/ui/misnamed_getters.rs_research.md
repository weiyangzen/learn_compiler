# Research: sources/rust-clippy/tests/ui/misnamed_getters.rs
## Purpose
This listed Clippy UI source is a focused regression test for getter methods returning fields with mismatched names. It is 161 lines long and exercises `misnamed_getters` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `misnamed_getters`.
- Top-level functions include `a`, `a_mut`, `b`, `b_mut`, `c`, `c_mut`, `a_unchecked`, `a_unchecked_mut`, and 9 more.
- Structs: `A`, `D`.
- Impl blocks cover `A`, `B`, `core::ops::Deref for D`, `core::ops::DerefMut for D`, `D`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, unsafe blocks or unsafe functions so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![allow(unused)]`
- `#![allow(clippy::struct_field_names)]`
- `#![warn(clippy::misnamed_getters)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/misnamed_getters.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Unsafe-code examples make type preservation and diagnostic span precision especially important.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 18 expected diagnostic marker(s), primarily for `misnamed_getters`.
- Local declaration count: 24 parsed declarations and 18 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
