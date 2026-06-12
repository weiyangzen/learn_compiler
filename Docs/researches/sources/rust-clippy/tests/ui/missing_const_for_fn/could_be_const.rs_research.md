# Research: sources/rust-clippy/tests/ui/missing_const_for_fn/could_be_const.rs
## Purpose
This listed Clippy UI source is a focused regression test for functions that should be suggested as `const fn`. It is 280 lines long and exercises `missing_const_for_fn` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `missing_const_for_fn`.
- Top-level functions include `new`, `const_generic_params`, `one`, `two`, `string`, `four`, `generic`, `sub`, and 19 more.
- Structs: `Game`, `A`, `B`, `D`, `Foo`, `Wrapper`, `Other`, `Struct`, and 2 more.
- Traits: `FooTrait`, `Trait`.
- Modules: `with_drop`, `const_fn_stabilized_before_msrv`, `msrv`, `with_extern`, `issue12677`, `with_ty_alias`, `extern_fn`, `issue_15079`.
- Impl blocks cover `Game`, `Drop for A`, `B`, `const Drop for D`, `Foo`, `Wrapper`, `Other`, `FooTrait for ()`, and 3 more.
- The examples rely on method calls such as `is_ascii_digit` and associated calls such as `String::new`, `Vec::new`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, unsafe blocks or unsafe functions, const contexts so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::missing_const_for_fn)]`
- `#![allow(incomplete_features, clippy::let_and_return, clippy::missing_transmute_annotations)]`
- `#![feature(const_trait_impl)]`
Imports/extern crates used by the examples:
- `use std::mem::transmute;`
- MSRV attributes present: `1.45`, `1.46`, `1.47.0`, `1.56`, `1.58`, `1.60`, `1.61`, `1.62`.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/missing_const_for_fn/could_be_const.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- MSRV gates are explicitly tested, so changing stabilization thresholds can flip expected diagnostics.
- Unsafe-code examples make type preservation and diagnostic span precision especially important.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 30 expected diagnostic marker(s), primarily for `missing_const_for_fn`.
- Local declaration count: 58 parsed declarations and 30 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
