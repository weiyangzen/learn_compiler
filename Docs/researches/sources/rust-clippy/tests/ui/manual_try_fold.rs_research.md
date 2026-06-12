# Research: sources/rust-clippy/tests/ui/manual_try_fold.rs
## Purpose
This listed Clippy UI source is a focused regression test for fallible `fold` patterns that should become `try_fold`. It is 145 lines long and exercises `manual_try_fold` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `manual_try_fold`.
- Top-level functions include `from_residual`, `from_output`, `branch`, `main`, `msrv_too_low`, `msrv_juust_right`, `fold`.
- Structs: `NotOption`, `NotOptionResidual`, `NotOptionButWorse`, `NotOptionButWorseResidual`, `Foo`, `Fold`.
- Traits: `Bar`.
- Modules: `issue11876`.
- Impl blocks cover `FromResidual<R> for NotOption`, `Residual<()> for NotOptionResidual`, `Try for NotOption`, `FromResidual<R> for NotOptionButWorse`, `Residual<()> for NotOptionButWorseResidual`, `Try for NotOptionButWorse`, `Bar for Foo`.
- The examples rely on method calls such as `checked_add`, `fold`, `iter`, `try_fold`, `unwrap` and associated calls such as `NotOptionButWorse::default`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![allow(clippy::unnecessary_fold, unused)]`
- `#![warn(clippy::manual_try_fold)]`
- `#![feature(try_trait_v2)]`
- `#![feature(try_trait_v2_residual)]`
Harness directives declared in the file:
- `//@aux-build:proc_macros.rs`
- `//@no-rustfix`
Imports/extern crates used by the examples:
- `use std::ops::{ControlFlow, FromResidual, Residual, Try};`
- `extern crate proc_macros;`
- MSRV attributes present: `1.26.0`, `1.27.0`.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/manual_try_fold.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. Macro usage also connects this test to Clippy's expansion-aware span filtering. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Suggestion applicability is part of the test surface; some diagnostics are intentionally not rustfix-applied.
- Macro expansion hygiene matters; false positives or malformed suggestions from expanded spans would regress this test.
- MSRV gates are explicitly tested, so changing stabilization thresholds can flip expected diagnostics.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@aux-build:proc_macros.rs`
- Harness directive `//@no-rustfix`
- Inline `//~` annotations assert 4 expected diagnostic marker(s), primarily for `manual_try_fold`.
- Local declaration count: 22 parsed declarations and 4 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
