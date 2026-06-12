# Research: sources/rust-clippy/tests/ui/missing_trait_methods.rs
## Purpose
This listed Clippy UI source is a focused regression test for trait impls that omit overridable methods. It is 71 lines long and exercises `missing_trait_methods` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `missing_trait_methods`.
- Top-level functions include `provided`, `required`, `a`, `b`, `one`, `two`, `three`, `main`, and 1 more.
- Structs: `Partial`, `Complete`.
- Traits: `A`, `B`, `MissingMultiple`.
- Impl blocks cover `A for Partial`, `B for Partial`, `A for Complete`, `B for Complete`, `MissingMultiple for Partial`, `PartialEq<Partial> for Partial`.
- The examples rely on method calls such as `as_ref`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![allow(unused, clippy::needless_lifetimes)]`
- `#![warn(clippy::missing_trait_methods)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/missing_trait_methods.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 6 expected diagnostic marker(s), primarily for `missing_trait_methods`.
- Local declaration count: 20 parsed declarations and 6 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
