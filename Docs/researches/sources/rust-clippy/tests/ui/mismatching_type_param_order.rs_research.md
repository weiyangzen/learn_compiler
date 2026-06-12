# Research: sources/rust-clippy/tests/ui/mismatching_type_param_order.rs
## Purpose
This listed Clippy UI source is a focused regression test for trait/impl generic type parameter order mismatches. It is 74 lines long and exercises `mismatching_type_param_order` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `mismatching_type_param_order`.
- Top-level functions include `main`.
- Structs: `Foo`, `FooLifetime`, `Bar`.
- Enums: `FooEnum`.
- Impl blocks cover `Foo<B, A>`, `Foo<C, A>`, `Foo<A, B>`, `FooLifetime<'m, 'l, B, A>`, `Bar`, `FooEnum<C, A, B>`, `FooUnion<B, A> where A: Copy`, `Foo<(K, V), B>`, and 1 more.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::mismatching_type_param_order)]`
- `#![allow(clippy::disallowed_names, clippy::needless_lifetimes)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/mismatching_type_param_order.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 10 expected diagnostic marker(s), primarily for `mismatching_type_param_order`.
- Local declaration count: 14 parsed declarations and 10 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
