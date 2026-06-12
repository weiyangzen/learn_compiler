# Research: sources/rust/src/librustdoc/visit_lib.rs

## Purpose
This module extends rustdoc effective visibility tracking to external crates so rustdoc can reason about public external items that become reachable through inlining or reexports.

## Important APIs/Data Structures
`RustdocEffectiveVisibilities` wraps an `extern_public: DefIdSet` and exposes `is_directly_public`, `is_exported`, and `is_reachable` through a macro. For local def ids these delegate to `tcx.effective_visibilities`; for external def ids they check `extern_public`. `LibEmbargoVisitor` recursively marks public external items.

## Control Flow
`lib_embargo_visit_item` asserts the input is external, constructs a visitor with the current `document_hidden` setting, and starts at the requested external item. `visit_item` inserts the item unless it is doc-hidden and hidden items are not requested; modules recurse into `visit_mod`. `visit_mod` guards against cycles with `visited_mods`, scans module children, and visits public child definitions.

## Dependencies
The file depends on rustc `DefKind`, `DefIdSet`, `TyCtxt`, and rustdoc `DocContext`.

## Integration Points
`visit_ast.rs` calls `lib_embargo_visit_item` when cross-crate reexports are considered, so later strip/visibility logic can treat external public items consistently.

## Risks
The file explicitly notes that the model may not be exhaustive. Only public module children are traversed, and doc-hidden handling depends on rustdoc's current flag.

## Test/Build Signals
No local unit tests are defined. Rustdoc reexport and cross-crate inlining tests provide behavioral coverage.
