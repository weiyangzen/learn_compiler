# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/bind_pat.rs

## Purpose
This file implements type inlay hints for identifier binding patterns, including `let` bindings and parameters. It shows inferred binding types and can provide edits that insert explicit type ascriptions.

## Important APIs/Data Structures
The primary API is `pub(super) fn hints(...) -> Option<()>`, taking a target `ast::IdentPat`. It uses `Semantics::type_of_binding_in_pat`, `resolve_bind_pat_to_const`, and shared helpers `label_of_ty`, `ty_to_text_edit`, and `closure_has_block_body`. `TypeHintsPlacement` controls whether let-statement hints attach immediately after the binding or at end of line. `is_named_constructor` is a local heuristic for suppressing hints when the initializer already names the constructed type.

## Control Flow
The pass first requires `config.type_hints`. It accepts bare function/closure parameters and let statements without explicit types, while honoring settings that hide closure parameter and closure initialization hints. It descends through attributes, obtains the binding type, skips unknown types and const pattern bindings, renders a type label, optionally hides named-constructor cases, and constructs an optional text edit if the surrounding syntax can accept `: Ty`. It then chooses the hint range, including the colon token when present, and optionally expands the range to the whole let statement for end-of-line placement.

## Dependencies
The file depends on `hir::Semantics` and `DisplayTarget` for semantic type lookup and rendering. It uses `ide_db::RootDatabase` and `FamousDefs` for navigation/rendering context, `itertools::Itertools` for generic argument formatting in the constructor heuristic, and `syntax` AST matching utilities.

## Integration Points
This is one of the central type-hint producers called by the inlay hints traversal for `IdentPat` nodes. It integrates with closure return tests in the same test module and shares rendering/edit helpers with other type-hint modules. The produced hints use `InlayKind::Type` and resolve to the binding pattern range.

## Risks
The constructor hiding heuristic depends on syntactic path/call shapes and callable kind, so it can miss or over-hide unusual constructors, aliases, or macro-expanded syntax. Text edits must insert at the right colon or pattern boundary and may become invalid if pattern grammar changes. End-of-line placement changes the hint range and can interact with chained initializer formatting.

## Test/Build Signals
The large inline test module covers let bindings, parameters, closure-specific hiding, generic and impl-trait rendering, text edits, constructor suppression, iterator/for patterns, macro/synthetic syntax, associated type bounds, const generics, and regression cases. Running ide inlay hint tests for `bind_pat` provides the strongest signal.
