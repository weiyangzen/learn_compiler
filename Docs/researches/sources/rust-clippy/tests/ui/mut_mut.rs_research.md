# Research: sources/rust-clippy/tests/ui/mut_mut.rs
## Purpose
This listed Clippy UI source is a focused regression test for nested mutable references. It is 92 lines long and exercises `mut_mut` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `mut_mut`.
- Top-level functions include `fun`, `less_fun`, `main`, `issue939`, `issue6922`, `foo`, `bar`, `allow_works`.
- Structs: `Foo`.
- Modules: `issue9035`.
- Impl blocks cover `Foo<'_>`.
- Local macros include `mut_ptr`, usually to check macro hygiene and suggestion applicability.
- The examples rely on method calls such as `iter`, `skip`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, macro-expanded examples so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::mut_mut)]`
- `#![allow(unused)]`
Harness directives declared in the file:
- `//@aux-build:proc_macros.rs`
Imports/extern crates used by the examples:
- `extern crate proc_macros;`
- `use proc_macros::{external, inline_macros};`
- `use std::fmt::Display;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/mut_mut.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@aux-build:proc_macros.rs`
- Inline `//~` annotations assert 7 expected diagnostic marker(s), primarily for `mut_mut`.
- Local declaration count: 12 parsed declarations and 7 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
