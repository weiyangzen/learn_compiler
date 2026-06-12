# Research: sources/rust/compiler/rustc_hir/src/lints.rs

## Purpose
Defines the data structure used to store lints that arise during AST lowering but cannot be emitted until HIR exists.

## Important APIs/Data Structures
- `DelayedLints = Box<[DelayedLint]>` is the serialized collection type.
- `DelayedLint` contains `lint_id`, target `HirId`, `MultiSpan`, and a boxed callback producing a diagnostic.
- The callback accepts a `DiagCtxtHandle`, lint `Level`, and erased lint payload, returning `Diag<'a, ()>`.
- Manual `Debug` prints stable metadata while intentionally omitting the callback.

## Control Flow
The module only defines storage. Producers stash `DelayedLint` values during lowering; later lint infrastructure invokes the callback once HIR IDs and lint attachment points are available.

## Dependencies
Depends on `rustc_lint_defs::LintId`, `rustc_errors` diagnostic types, `rustc_error_messages::MultiSpan`, and `rustc_data_structures::sync::{DynSend,DynSync}` to keep callbacks thread-safe for compiler infrastructure.

## Integration Points
AST lowering and lint emission bridge through this type. `HirId` ties the delayed lint to the HIR node that should receive the diagnostic.

## Risks
The boxed `FnOnce` is opaque, so debug output cannot show diagnostic construction details. The erased `Any` payload requires producer and consumer agreement. Incorrect `HirId` assignment during lowering can attach delayed lints to the wrong node.

## Test/Build Signals
No direct tests. Indirect signals are lint UI tests that require diagnostics generated during lowering to appear after HIR construction.
