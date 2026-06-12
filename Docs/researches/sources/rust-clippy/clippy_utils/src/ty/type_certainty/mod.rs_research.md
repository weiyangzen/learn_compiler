# Research: sources/rust-clippy/clippy_utils/src/ty/type_certainty/mod.rs

## Purpose
This module implements `expr_type_is_certain`, a heuristic that decides whether an expression's type can be determined from the expression itself, its subexpressions, locals, and arguments, without relying on surrounding inference context.

## Important APIs/data structures
The public API is `expr_type_is_certain`. Internals include `expr_type_certainty`, `CertaintyVisitor`, `type_certainty`, `generic_args_certainty`, `qpath_certainty`, `param_certainty`, `path_segment_certainty`, `update_res`, `type_is_inferable_from_arguments`, `self_ty`, `adt_def_id`, and `contains_param`.

## Control flow
Expression analysis recursively assigns `Certainty` to expression kinds. Literals without suffixes are uncertain outside call arguments; arrays and calls join or meet subexpression certainty depending on how inference can flow from arguments. Paths are analyzed segment by segment, including generic arguments and parent certainty. Locals derive certainty from parameter annotations, local type annotations, or initializers. After each expression, the actual typeck result attaches an ADT `DefId` when available or clears IDs for non-ADT types.

## Dependencies
The module depends on rustc AST literal kinds, HIR visitors and path structures, `LateContext`, type information, and `crate::paths::lookup_path` for repairing `Res::Err` path segments. It uses the sibling `certainty` module for combining results.

## Integration points
`ty/mod.rs` re-exports `expr_type_is_certain` for lints that need to avoid suggestions when type inference context is essential. It interacts with path lookup to resolve type-relative associated items when the parent ADT is known.

## Risks
The module states that false negatives are acceptable, but false positives are bugs. It has limited expression-kind coverage and returns `Uncertain` for many constructs. Generic inference checks assume all type parameters appearing in inputs make a call's output inferable from arguments. `update_res` only repairs a path when lookup finds exactly one matching `DefId`.

## Test/build signals
There are no local tests. Validation comes from downstream lint tests and debug assertions that ensure non-type resolutions do not leak `DefId`s in certainty values.
