# Research: sources/rust-clippy/tests/ui/missing_inline.rs
## Purpose
This listed Clippy UI source is a focused regression test for public functions missing `#[inline]` in library-like crates. It is 106 lines long and exercises `missing_inline_in_public_items` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `missing_inline_in_public_items`.
- Top-level functions include `foo`, `pub_foo`, `pub_foo_inline`, `pub_foo_inline_always`, `pub_foo_no_inline`, `Bar_a`, `Bar_b`, `PubBar_a`, and 5 more.
- Structs: `Foo`, `PubFoo`, `S`.
- Enums: `FooE`, `PubFooE`.
- Traits: `Bar`, `PubBar`, `Foo`.
- Modules: `module`, `pub_module`, `issue15301`, `issue15491`.
- Impl blocks cover `PubBar for Foo`, `PubBar for PubFoo`, `Foo`, `PubFoo`.

## Control Flow
The file is organized as independent functions/modules rather than a runtime scenario; the UI harness compiles it and checks diagnostics statically. It deliberately covers loop constructs, unsafe blocks or unsafe functions so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::missing_inline_in_public_items)]`
- `#![crate_type = "dylib"]`
- `#![allow(dead_code, non_snake_case)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/missing_inline.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Unsafe-code examples make type preservation and diagnostic span precision especially important.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 6 expected diagnostic marker(s), primarily for `missing_inline_in_public_items`.
- Local declaration count: 29 parsed declarations and 6 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
