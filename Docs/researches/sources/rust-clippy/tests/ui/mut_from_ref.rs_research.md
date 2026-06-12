# Research: sources/rust-clippy/tests/ui/mut_from_ref.rs
## Purpose
This listed Clippy UI source is a focused regression test for APIs returning mutable references from immutable inputs. It is 97 lines long and exercises `mut_from_ref` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `mut_from_ref`.
- Top-level functions include `this_wont_hurt_a_bit`, `ouch`, `fail`, `fail_lifetime`, `fail_double`, `fail_tuples`, `fail_box`, `works`, and 7 more.
- Structs: `Foo`, `RefMut`.
- Traits: `Ouch`.
- Impl blocks cover `Foo`, `Ouch for Foo`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, unsafe blocks or unsafe functions so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::mut_from_ref)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/mut_from_ref.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Unsafe-code examples make type preservation and diagnostic span precision especially important.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 8 expected diagnostic marker(s), primarily for `mut_from_ref`.
- Local declaration count: 20 parsed declarations and 8 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
