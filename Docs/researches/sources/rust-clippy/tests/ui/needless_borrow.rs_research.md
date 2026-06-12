# Research: sources/rust-clippy/tests/ui/needless_borrow.rs
## Purpose
This listed Clippy UI source is a focused regression test for extra reference layers removed by auto-deref/autoref. It is 300 lines long and exercises `needless_borrow` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `needless_borrow`.
- Top-level functions include `main`, `ref_mut_i32`, `foo`, `foo_ref`, `from`, `x`, `mut_ref`, `f`, and 10 more.
- Structs: `S`, `Wrap`, `Foo`.
- Traits: `Foo`, `FooRef`, `Trait`, `X`.
- Modules: `issue9160`, `issue_10253`.
- Impl blocks cover `Foo for &'_ ()`, `Foo for i32`, `Foo for &'_ i32`, `FooRef for ()`, `FooRef for &'_ ()`, `From<S> for u32`, `From<&S> for u32`, `Trait for &'a str`, and 3 more.
- The examples rely on method calls such as `capacity`, `foo`, `foo_ref`, `into`, `len`, `unwrap_or` and associated calls such as `ManuallyDrop::new`, `String::from`, `String::new`, `Vec::new`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, branching and pattern matching, unsafe blocks or unsafe functions, const contexts so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::needless_borrow)]`
Imports/extern crates used by the examples:
- `use std::mem::ManuallyDrop;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/needless_borrow.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Unsafe-code examples make type preservation and diagnostic span precision especially important.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 28 expected diagnostic marker(s), primarily for `needless_borrow`.
- Local declaration count: 38 parsed declarations and 28 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
