# Research: sources/rust-clippy/tests/ui/needless_borrows_for_generic_args.rs

## Purpose

`sources/rust-clippy/tests/ui/needless_borrows_for_generic_args.rs` is a Rust Clippy UI test for needless borrows passed to generic APIs. It configures the local lint set with crate attributes and inline compiletest annotations so the UI harness can verify when `needless_borrows_for_generic_args` should warn, when it should stay silent, and how suggestions interact with surrounding Rust syntax.

## Important APIs and Data Structures

- Target behavior: needless borrows passed to generic APIs; focus area: borrow/autoderef and generic trait-bound inference.
- Lint configuration references: `clippy::needless_borrows_for_generic_args, clippy::unnecessary_to_owned, clippy::unnecessary_literal_unwrap, clippy::needless_borrow, clippy::msrv`.
- Local declarations: fn items: main, deref, deref_target_is_x, multiple_constraints, multiple_constraints_normalizes_to_same, only_sized, ref_as_ref_path, refs_only, multiple_constraints_normalizes_to_different, next and 13 more; struct items: X, Iter, A, S, CustomDrop, Y; trait items: RefsOnly; static/const items: T, SOME_STATIC, UNIT.
- Embedded intent/regression comments include: `https://github.com/rust-lang/rust-clippy/issues/9111#issuecomment-1277114280`, `issue 9111`, `issue 9710`, `issue 9739`, `issue 9782`, `issue 10535`.

## Control Flow

`main` drives the primary diagnostic matrix; for-loops exercise iterator/range behavior; if/else branches cover positive and negative simplification cases. The file intentionally mixes positive examples with permitted or boundary examples so the lint can distinguish real needless borrows for generic args cases from lookalikes. Diagnostic anchors appear beside the expressions or declarations that should trigger.

## Dependencies

standard/core imports: use core::ops::Deref, use std::any::Any, use std::ffi::OsStr, use std::fmt::{Debug, Display}, use std::path::Path, use std::process::Command.

## Integration Points

The file integrates with Clippy compiletest as a UI fixture: crate-level lint attributes enable or suppress lints, `//~` annotations mark expected diagnostics, and ordinary Rust declarations provide the compiler context needed by the lint.

## Risks

diagnostic spans must stay aligned with the `//~` anchors negative examples protect against over-eager linting embedded issue/regression comments indicate historically fragile behavior

## Test and Build Signals

Success signal: compiling this 358-line UI fixture under Clippy emits the expected `needless_borrows_for_generic_args`-related diagnostics at 11 inline marker(s). Allow attributes (2) suppress neighboring lints so this file remains focused on its target behavior.
