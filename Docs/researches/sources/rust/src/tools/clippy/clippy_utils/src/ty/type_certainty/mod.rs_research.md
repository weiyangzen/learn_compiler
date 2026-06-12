# Research: sources/rust/src/tools/clippy/clippy_utils/src/ty/type_certainty/mod.rs

## Purpose
This module implements a conservative heuristic, `expr_type_is_certain`, that decides whether an expression's type can be determined from the expression, its subexpressions, and referenced locals/arguments without relying on surrounding context. It may return false negatives, but false positives are considered bugs.

## Important APIs/Data Structures
- `expr_type_is_certain(cx, expr)` is the public boolean entry point.
- `expr_type_certainty(cx, expr, in_arg)` computes the underlying `Certainty`.
- `CertaintyVisitor` walks HIR type syntax and marks inference/wildcards or uncertain paths.
- `type_certainty`, `generic_args_certainty`, `qpath_certainty`, `param_certainty`, and `path_segment_certainty` evaluate specific syntax forms.
- `update_res` repairs some `Res::Err` path segments by reconstructing a def path and calling `lookup_path`.
- `type_is_inferable_from_arguments`, `self_ty`, `adt_def_id`, and `contains_param` support call/method inference decisions.

## Control Flow
Expression analysis recurses by expression kind. Unary, field, index, and address-of forward certainty from the inner expression. Arrays use join semantics, tuples use meet semantics, calls combine callee certainty with argument certainty only when all type parameters appear in inputs, and method calls update receiver `DefId` from the resolved method self type. Unsuffixed numeric literals outside arguments are uncertain; casts use the explicit target type; if/else joins branch certainty; paths and struct expressions delegate to path analysis.

Type analysis walks HIR types and becomes uncertain on inference markers. Path analysis folds each segment, accounting for generic arguments, explicit self types, locals, parameter annotations, local initializer certainty, primitive/self resolutions, and whether the path is expected to resolve to a type. After expression certainty is computed, the actual typeck result's ADT `DefId` is attached when available or cleared otherwise.

## Dependencies
The module depends on `certainty.rs`, `crate::paths::{lookup_path, PathNS}`, rustc AST literal suffix enums, HIR visitor/path/type nodes, `LateContext`, rustc type structures, spans, and path resolution metadata.

## Integration Points
`ty/mod.rs` re-exports `expr_type_is_certain`, making this heuristic available to lints that need to know whether removing or changing surrounding type context is safe. `update_res` integrates with `paths.rs` to resolve type-relative path segments when HIR resolution is incomplete but parent certainty carries a `DefId`.

## Risks
The heuristic is intentionally conservative and incomplete. New HIR expression kinds default to uncertain until handled. The call inference check only verifies that generic type parameters occur in input types, which is a heuristic for whether arguments determine the result. Reconstructing paths in `update_res` can fail for aliases, re-exports, or multiple matching definitions. Incorrect def-id retention can turn into false positives, so the module uses debug assertions to enforce no value-path def ids leak out.

## Test/Build Signals
There are no local tests. Relevant validation comes from lints that rely on `expr_type_is_certain`, especially cases involving unsuffixed literals, generic functions, method autoderef, local type annotations, closures/parameters, struct constructors, turbofish generics, aliases, and paths with `Res::Err`.
