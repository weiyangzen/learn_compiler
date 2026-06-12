# Research: sources/rust/src/tools/rust-analyzer/crates/hir/src/term_search/expr.rs

## Purpose
This file defines the expression tree used by term search and implements conversion from a search result into Rust source code. It is the bridge between abstract type-reachability paths and user-facing code snippets.

## Important APIs/Data Structures
`Expr<'db>` has variants for constants, statics, locals, const params, famous literals, function calls, method calls, enum variants, structs, tuples, field projection, references, and `Many(Type)`. `gen_source_code` renders an expression using `SemanticsScope`, `FindPathConfig`, and `DisplayTarget`. `ty` computes the HIR type at the root of the expression tree. `traits_used` records traits needed for generated method calls. Helper functions `mod_item_path`, `mod_item_path_str`, and `container_name` resolve paths and associated item containers.

## Control Flow
Rendering is variant-driven. Simple values render as local names or module paths. Calls recursively render parameter expressions and then choose free function syntax, inherent associated syntax, or trait-qualified syntax. Struct and enum constructors render tuple, record, or unit syntax based on `StructKind`. Field access and references guard against illegal `Expr::Many` placement. Type computation mirrors the same variants, applying generic arguments for functions, methods, ADTs, and fields.

## Dependencies
The file relies on HIR wrappers such as `Function`, `Type`, `Trait`, `Field`, `Struct`, and `EnumVariant`; `hir_def::FindPathConfig`; `hir_expand::mod_path::ModPath`; `hir_ty::display`; `span::Edition`; and `itertools::Itertools` for joining rendered arguments.

## Integration Points
`term_search.rs` and `tactics.rs` create `Expr` values, while IDE-facing code can render them and inspect `traits_used` to determine imports. Path resolution goes through the current `SemanticsScope`, so generated code is contextual and respects import path preferences.

## Risks
Path lookup can fail and returns `DisplaySourceCodeError::PathNotFound`. Trait method rendering intentionally uses fully qualified trait calls, but generated code still depends on trait visibility and imports handled outside this file. `contains_many_in_illegal_pos` prevents invalid macro-placeholder forms such as field access on a placeholder, but missed cases could produce syntactically invalid suggestions.

## Test/Build Signals
There are no direct tests here. Signals come from term-search and assist tests that verify generated source code, path rendering, associated item qualification, and placeholder handling.
