# Research: sources/rust-clippy/tests/ui/missing_const_for_fn/cant_be_const.rs
## Purpose
This listed Clippy UI source is a focused regression test for functions that must not be suggested as `const fn`. It is 308 lines long and exercises `missing_const_for_fn` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `missing_const_for_fn`.
- Top-level functions include `already_const`, `random`, `random_caller`, `get_y`, `new`, `foo_is_copy`, `f`, `g`, and 23 more.
- Structs: `Game`, `Foo`, `Point`, `A`, `B`, `F`, `Issue10617`, `Wrapper`, and 4 more.
- Enums: `A`.
- Traits: `Foo`.
- Modules: `with_test_fn`, `with_drop`, `const_fn_stabilized_after_msrv`, `msrv`, `with_ty_alias`, `issue14020`, `issue14290`, `issue14091`.
- Impl blocks cover `Game`, `Foo`, `std::ops::Add for Point`, `Drop for A`, `A`, `B`, `Issue10617`, `Deref for Wrapper<T>`, and 5 more.
- The examples rely on method calls such as `as_ptr`, `is_ascii_digit` and associated calls such as `Foo::new`, `ManuallyDrop::new`, `helper::unstably_const_fn`.

## Control Flow
The file is organized as independent functions/modules rather than a runtime scenario; the UI harness compiles it and checks diagnostics statically. It deliberately covers loop constructs, unsafe blocks or unsafe functions, const contexts so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::missing_const_for_fn)]`
- `#![feature(type_alias_impl_trait)]`
Harness directives declared in the file:
- `//@ check-pass`
- `//@aux-build:helper.rs`
- `//@aux-build:../auxiliary/proc_macros.rs`
Imports/extern crates used by the examples:
- `extern crate helper;`
- `extern crate proc_macros;`
- `use proc_macros::with_span;`
- `use std::ops::Add;`
- `use std::ops::{Deref, DerefMut};`
- `use std::mem::ManuallyDrop;`
- `use std::ops::{Deref, DerefMut};`
- MSRV attributes present: `1.46.0`, `1.55`, `1.57`, `1.58`, `1.61`, `1.82`, `1.87`.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/missing_const_for_fn/cant_be_const.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- MSRV gates are explicitly tested, so changing stabilization thresholds can flip expected diagnostics.
- Unsafe-code examples make type preservation and diagnostic span precision especially important.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@ check-pass`
- Harness directive `//@aux-build:helper.rs`
- Harness directive `//@aux-build:../auxiliary/proc_macros.rs`
- There are no inline diagnostic markers; the file is likely a check-pass or regression guard for absence of the lint.
- `check-pass` indicates successful compilation without diagnostics is the expected signal.
- Local declaration count: 66 parsed declarations and 0 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
