# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/view_hir.rs

## Purpose
This small IDE debug feature shows the lowered HIR around the cursor position. It is intended for rust-analyzer developers inspecting how syntax maps into HIR.

## Important APIs and Data Structures
The single API is `view_hir(db, position) -> String`. It creates `Semantics`, parses the target file with guessed edition, gets the token at the offset, and calls `sema.debug_hir_at`.

## Control Flow
The implementation uses a closure returning `Option<String>` so that missing tokens or non-lowerable positions short-circuit. If no HIR debug output is available, it returns the user-visible fallback string `Not inside a lowerable item`.

## Dependencies
Dependencies are limited to `hir::Semantics`, `ide_db::{FilePosition, RootDatabase}`, and `syntax::AstNode` for token access through syntax nodes.

## Integration Points
The function is exposed through the IDE action `View Hir`. It integrates directly with HIR lowering through `Semantics::debug_hir_at`, so output format is owned by the HIR layer rather than this module.

## Risks
The feature has little local logic, but it is sensitive to cursor token selection and HIR debug output changes. It does not distinguish parse failures, empty files, and unsupported syntax beyond the generic fallback.

## Test/Build Signals
There are no local tests. Compile-time compatibility with `Semantics` is the main signal; manual testing involves invoking the action inside and outside lowerable items.
