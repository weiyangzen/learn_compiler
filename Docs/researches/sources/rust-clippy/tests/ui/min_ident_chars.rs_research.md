# Research: sources/rust-clippy/tests/ui/min_ident_chars.rs
## Purpose
This listed Clippy UI source is a focused regression test for identifier length threshold linting. It is 175 lines long and exercises `min_ident_chars` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `min_ident_chars`.
- Top-level functions include `a`, `main`, `b`, `wrong_pythagoras`, `fmt`, `issue13396`, `f`, `long`, and 4 more.
- Structs: `A`, `B`, `O`, `i`, `Vec4`, `AA`, `Array`, `Issue13396`.
- Enums: `C`.
- Traits: `Trait`, `D`.
- Modules: `issue_11163`.
- Impl blocks cover `core::fmt::Display for Issue13396`, `core::fmt::Debug for Issue13396`, `D for Issue13396`.
- The examples rely on method calls such as `enumerate`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, const contexts so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![allow(irrefutable_let_patterns, nonstandard_style, unused)]`
- `#![allow(clippy::struct_field_names)]`
- `#![warn(clippy::min_ident_chars)]`
Harness directives declared in the file:
- `//@aux-build:proc_macros.rs`
Imports/extern crates used by the examples:
- `extern crate proc_macros;`
- `use proc_macros::{external, with_span};`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/min_ident_chars.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@aux-build:proc_macros.rs`
- Inline `//~` annotations assert 45 expected diagnostic marker(s), primarily for `min_ident_chars`.
- Local declaration count: 27 parsed declarations and 45 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
