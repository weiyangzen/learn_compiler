# Research: sources/rust-clippy/clippy_utils/src/hir_utils.rs

## Purpose
`hir_utils.rs` provides span-insensitive comparison and hashing for rustc HIR nodes. It lets Clippy lints decide whether two expressions, blocks, paths, patterns, types, or statements are structurally equivalent without treating spans, `HirId`s, local binding names, and some macro hygiene details as literal identity. It also exposes small generic helpers for option/slice comparison and ambiguous literal detection.

## Important APIs/data structures
`PathCheck` controls whether paths are compared exactly or by resolved `Res`. `SpanlessEq` is the main equality facade; it carries the `LateContext`, optional type-check results, side-effect policy, optional expression fallback callback, and path-comparison mode. `HirEqInterExpr` is the stateful inter-expression comparer that maps left-side local bindings and local items to right-side counterparts while recursively comparing HIR nodes. `SpanlessHash` computes hashes intended to be compatible with the equality rules. Public helpers include `both`, `both_some_and`, `over`, `count_eq`, `eq_expr_value`, `hash_expr`, `hash_stmt`, `is_bool`, and `has_ambiguous_literal_in_expr`.

## Control flow
Callers usually construct `SpanlessEq::new(cx)` and call `eq_expr`, `eq_block`, or `eq_path`; those methods create a `HirEqInterExpr` with an evaluation `SyntaxContext`. `HirEqInterExpr` recursively compares statements, items, bodies, expressions, patterns, paths, generic arguments, const args, and types. Local bindings are recorded when patterns compare equal, so later `Res::Local` paths can compare equal even if their `HirId`s differ. `eq_expr` first checks macro contexts, then attempts constant evaluation when type-check information is available, then dispatches by `ExprKind`, including commuted/reversed binary comparisons for safe primitive operators. Blocks additionally compare source tokens between statements when in the root context so cfg-disabled code or empty macro expansions are not silently ignored.

`SpanlessHash` mirrors the same general traversal: it hashes node discriminants and semantic children while avoiding spans and most IDs. It substitutes evaluated constants when possible and uses a constant hash for locals because local equivalence depends on inter-expression binding maps. `has_ambiguous_literal_in_expr` recursively follows expression shapes and immutable local initializers to find unsuffixed integer or float literals that could change meaning under type context.

## Dependencies
This module depends heavily on rustc HIR, `LateContext`, `TypeckResults`, `SyntaxContext`, `DefKind`, `Res`, spans, lexer tokens, and `FxHasher`/`FxIndexMap`. It calls `ConstEvalCtxt` from `crate::consts`, macro backtrace utilities from `crate::macros`, source-context helpers from `crate::source`, `sym`, and `tokenize_with_text` re-exported from the utility crate.

## Integration points
`lib.rs` re-exports `HirEqInterExpr`, `SpanlessEq`, `SpanlessHash`, and the public helper functions for lint implementations. Duplicate-expression, same-arms, redundant-closure, simplification, and suggestion lints can use these APIs to group or compare HIR expressions while respecting macro hygiene and side effects. The `PathCheck::Resolution` mode integrates with rustc name resolution so lints can treat differently written paths to the same item as equivalent when generic arguments are still checked.

## Risks
The equality and hash implementations must stay in sync; if `eq` says two nodes are equal but `hash` diverges, `search_same`-style callers can miss duplicates. Macro context handling is conservative but complex, and mistakes can either equate different macro inputs or reject equivalent expansions. Type-check and const-eval availability changes behavior. Several HIR variants are intentionally unsupported or weakly handled, such as closures for equality and some type forms, so callers should not assume full semantic equivalence. Side-effect denial only covers the expression kinds modeled here and must be used deliberately.

## Test/build signals
Good signals include Clippy UI tests for duplicate branches, match arms, macro-expanded expressions, local binding renaming, cfg-disabled tokens, default constant equivalence, and ambiguous literal cases. Build failures are likely when rustc HIR enum variants, `ConstArgKind`, `TyKind`, or macro hygiene APIs change. Hash/equality regressions usually appear as missed lint diagnostics, new false positives around macro input, or unstable grouping of structurally equal expressions.
