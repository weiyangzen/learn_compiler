# Research: sources/rust-clippy/clippy_lints/src/derive/unsafe_derive_deserialize.rs

## Purpose
Implements `UNSAFE_DERIVE_DESERIALIZE`, warning when a type derives `serde::Deserialize` while its inherent impls contain unsafe APIs or user-provided unsafe blocks.

## Important APIs/Data Structures
The public entry is `pub(super) fn check`. It uses `paths::SERDE_DESERIALIZE.matches`, `is_lint_allowed`, `tcx.inherent_impls`, and an `UnsafeVisitor` implementing `rustc_hir::intravisit::Visitor` with `ControlFlow<()>` short-circuiting.

## Control Flow
The check first proves the impl is a derived `serde::Deserialize` impl for an ADT. It skips if the lint is allowed on the ADT. It then walks all inherent impl items for that ADT and stops at the first unsafe function header or user-provided unsafe block. `pin!` macro-generated unsafe blocks are ignored by checking the source callee diagnostic item.

## Dependencies
It depends on `clippy_utils::{is_lint_allowed, paths, sym}`, rustc HIR visitors, nested HIR traversal, and `super::UNSAFE_DERIVE_DESERIALIZE`.

## Integration Points
Called only from `derive/mod.rs` after that module has established an automatically derived impl. Diagnostics are emitted on the ADT HIR ID so lint levels on the type are respected.

## Risks
The analysis is intentionally coarse: any unsafe in inherent impls is treated as invariant-sensitive. Missed macro filtering or HIR traversal changes could cause noise around generated code.

## Test/Build Signals
UI tests should cover unsafe fns, unsafe blocks, safe impls, lint allows on the ADT, `pin!` exceptions, and serde path resolution.
