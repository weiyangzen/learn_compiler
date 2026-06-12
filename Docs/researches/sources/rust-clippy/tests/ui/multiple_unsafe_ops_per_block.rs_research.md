# Research: sources/rust-clippy/tests/ui/multiple_unsafe_ops_per_block.rs
## Purpose
This listed Clippy UI source is a focused regression test for unsafe blocks containing more than one unsafe operation. It is 448 lines long and exercises `multiple_unsafe_ops_per_block` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `multiple_unsafe_ops_per_block`.
- Top-level functions include `raw_ptr`, `not_very_safe`, `test1`, `test2`, `test3`, `test_all`, `correct1`, `correct2`, and 22 more.
- Structs: `Sample`, `X`, `T`, `S`.
- Traits: `X`.
- Impl blocks cover `Sample`.
- Local macros include `twice`, `unsafe_twice`, `double_non_arg_unsafe`, `unsafe_with_arg`, `ignore`, usually to check macro hygiene and suggestion applicability.
- The examples rely on method calls such as `not_very_safe`, `unwrap_unchecked` and associated calls such as `T::X`, `char::from_u32_unchecked`, `core::char::from_u32_unchecked`, `core::ptr::null`, `str::from_utf8_unchecked`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers unsafe blocks or unsafe functions, const contexts, macro-expanded examples so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::multiple_unsafe_ops_per_block)]`
Harness directives declared in the file:
- `//@needs-asm-support`
- `//@aux-build:proc_macros.rs`
Imports/extern crates used by the examples:
- `extern crate proc_macros;`
- `use proc_macros::external;`
- `use core::arch::asm;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/multiple_unsafe_ops_per_block.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Unsafe-code examples make type preservation and diagnostic span precision especially important.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@needs-asm-support`
- Harness directive `//@aux-build:proc_macros.rs`
- Inline `//~` annotations assert 24 expected diagnostic marker(s), primarily for `multiple_unsafe_ops_per_block`.
- Local declaration count: 41 parsed declarations and 24 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
