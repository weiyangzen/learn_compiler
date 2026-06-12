# Research: sources/rust/compiler/rustc_ast_lowering/src/pat.rs

## Purpose

`pat.rs` lowers AST pattern syntax into HIR pattern nodes. It handles ordinary patterns, tuple/slice rest semantics, identifier binding versus path constants, pattern expressions, guarded/or/struct/range patterns, and the newer type-pattern range representation used by pattern types.

## Important APIs and Data Structures

- `LoweringContext::lower_pat()` allocates a lowered `hir::Pat`; `lower_pat_mut()` performs the actual AST `PatKind` match.
- `lower_pat_tuple()` lowers tuple and tuple-struct elements and records the first `..` position as `hir::DotDotPos`.
- `lower_pat_slice()` splits slice patterns into `before`, optional `slice`, and `after` components, including `binding @ ..` recovery.
- `lower_pat_ident()` decides whether an identifier pattern is a local binding or a path-like pattern expression based on resolver results.
- `pat_wild_with_node_id_of()` and `pat_with_node_id_of()` build HIR pattern nodes while preserving already-lowered HIR IDs.
- `ban_extra_rest_pat()` and `ban_illegal_rest_pat()` emit diagnostics for invalid `..` placement while producing recoverable HIR.
- `lower_expr_within_pat()` converts allowed expression forms inside patterns into `hir::PatExpr`.
- `lower_ty_pat()`, `lower_ty_pat_mut()`, `lower_excluded_range_end()`, and `lower_ty_pat_range_end()` lower `TyPat` ranges, not-null patterns, and generated range endpoints.

## Control Flow

`lower_pat_mut()` uses `ensure_sufficient_stack()` and loops through parentheses to avoid unnecessary recursion for parenthesized patterns. It obtains a HIR id from the AST pattern id, matches the pattern kind, recursively lowers children where needed, then wraps the result with `pat_with_node_id_of()`.

Most AST pattern forms map directly to corresponding HIR forms: wild, never, missing, tuple, tuple struct, struct, box, deref, ref, range, guard, slice, or-pattern, and error. Path-like patterns use `lower_qpath()` with optional generic inference. Bare path patterns are represented as a `PatKind::Expr` containing a `PatExprKind::Path`, with separate HIR IDs for the expression and pattern wrapper.

Tuple lowering treats the first bare `..` as the tuple rest marker, emits `SubTupleBinding` for `ident @ ..`, and diagnoses any later rest patterns. Slice lowering is more permissive: it accepts `..` or `ident @ ..` as the middle slice, lowers that middle to `_` or `ident @ _`, then diagnoses any additional rest-like patterns while continuing to lower trailing elements.

Identifier lowering consults partial resolution. Unresolved or local resolutions become `PatKind::Binding`; multiple identifiers in or-patterns can share the same `Res::Local` and therefore the same binding HIR id via `ident_and_label_to_local_id`. Non-local resolutions are lowered as path expressions so constants and variants in pattern position are represented as expressions.

`lower_expr_within_pat()` accepts literals, included bytes, error expressions, optionally paths for range endpoints, and negated literals. Other arbitrary expressions emit `ArbitraryExpressionInPattern` and lower to an error literal so HIR remains well-formed.

Type-pattern ranges lower absent endpoints to generated anonymous constants calling lang-item min/max helpers, and exclusive upper bounds to a generated call to the range-sub lang item. These generated spans are marked as `PatTyRange` with pattern-type internal feature allowances.

## Dependencies

The file depends on AST pattern, expression, range, and type-pattern types; HIR pattern and const argument types; resolver results through `LoweringContext::get_partial_res()`; path lowering through `lower_qpath()`; expression/type/const lowering helpers in `LoweringContext`; diagnostic types from `errors`; stack growth protection from `rustc_data_structures::stack`; lang items; spans; and desugaring span marking.

## Integration Points

`item.rs` calls `lower_pat()` for function parameters and generated coroutine let-statements. Expression and block lowering use pattern lowering for locals, matches, closures, and other pattern-bearing constructs. `path.rs` is used for tuple struct, struct, path, and range endpoint path lowering. `lib.rs` supplies ID allocation, arena allocation, lang-item path construction, anonymous const creation, diagnostics, and pattern-type feature allow-lists.

The produced HIR patterns feed later name resolution validation, type checking, match checking, default binding mode analysis, and diagnostics tied to binding IDs and spans.

## Risks

Binding identity is subtle for or-patterns. Reusing the wrong HIR id for repeated local bindings can break later binding consistency checks, while failing to insert the first binding into `ident_and_label_to_local_id` can make later alternatives panic or resolve incorrectly.

Rest-pattern recovery must preserve valid HIR after errors. Tuple and slice patterns intentionally differ in how `ident @ ..` is handled, and extra `..` diagnostics must not drop surrounding patterns.

Pattern expressions are intentionally limited. Accidentally accepting arbitrary expressions would change language semantics; rejecting valid path or literal forms would regress macro-expanded and range patterns.

Generated type-pattern range constants create new defs and HIR IDs. They must use fresh node IDs, correct lang items, and desugared spans so type checking and feature gating see the intended representation.

## Test and Build Signals

Targeted tests should cover tuple and tuple-struct `..`, duplicate rest diagnostics, slice `binding @ ..`, or-pattern bindings sharing IDs, constants versus bindings in pattern position, range patterns with path endpoints, negated literals, arbitrary expression rejection, guard patterns, struct shorthand fields with attributes, and type-pattern ranges with missing or exclusive endpoints.

Build and validation signals include no duplicate HIR ID assertions, recoverable HIR after malformed patterns, correct HIR dumps for slice and tuple rest structure, and successful type checking for generated pattern-type range constants.
