# Research: sources/rust-clippy/tests/ui/missing_fields_in_debug.rs
## Purpose
This listed Clippy UI source is a focused regression test for manual `Debug` impls that omit fields. It is 215 lines long and exercises `missing_fields_in_debug` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `missing_fields_in_debug`.
- Top-level functions include `fmt`, `get`, `deref`, `main`.
- Structs: `NamedStruct1Ignored`, `NamedStructMultipleIgnored`, `Unit`, `UnnamedStruct1Ignored`, `UnnamedStructMultipleIgnored`, `NamedStructNonExhaustive`, `MultiExprDebugImpl`, `DerivedStruct`, and 6 more.
- Modules: `comment1175473620`.
- Impl blocks cover `fmt::Debug for NamedStruct1Ignored`, `fmt::Debug for NamedStructMultipleIgnored`, `fmt::Debug for Unit`, `fmt::Debug for UnnamedStruct1Ignored`, `fmt::Debug for UnnamedStructMultipleIgnored`, `fmt::Debug for NamedStructNonExhaustive`, `fmt::Debug for MultiExprDebugImpl`, `HasInner`, and 6 more.
- The examples rely on method calls such as `debug_struct`, `debug_tuple`, `field`, `finish`, `finish_non_exhaustive`, `get`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![allow(unused)]`
- `#![warn(clippy::missing_fields_in_debug)]`
Imports/extern crates used by the examples:
- `use std::fmt;`
- `use std::marker::PhantomData;`
- `use std::ops::Deref;`
- `use std::thread::LocalKey;`
- `use super::*;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/missing_fields_in_debug.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 3 expected diagnostic marker(s), primarily for `missing_fields_in_debug`.
- Local declaration count: 33 parsed declarations and 3 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
