# Research: sources/rust/src/tools/clippy/clippy_utils/src/hir_utils.rs

## Purpose

`hir_utils.rs` provides span-insensitive comparison and hashing for rustc HIR nodes. Clippy lints use it to decide whether two expressions, statements, blocks, paths, patterns, types, or bodies are structurally equivalent without treating spans, `HirId`s, local binding names, and selected macro hygiene differences as literal identity.

## Important APIs/data structures

- `PathCheck` selects exact path comparison or comparison by resolved `Res`.
- `SpanlessEq` is the public equality facade. It stores `LateContext`, optional type-check results, a side-effect policy, an optional expression fallback callback, and path-comparison mode.
- `HirEqInterExpr` is the stateful comparer used while comparing one expression tree against another. It tracks the evaluation `SyntaxContext`, cached previous contexts, left-to-right local binding maps, and local item maps.
- `SpanlessHash` computes hashes intended to match the spanless equality rules while omitting spans and most HIR identity.
- Helper APIs include `both`, `both_some_and`, `over`, `count_eq`, `eq_expr_value`, `hash_expr`, `hash_stmt`, `is_bool`, and `has_ambiguous_literal_in_expr`.

## Control flow

Callers create `SpanlessEq::new(cx)` and call `eq_expr`, `eq_block`, or `eq_path`; those wrappers create a `HirEqInterExpr` rooted at the supplied `SyntaxContext`. `HirEqInterExpr` recursively dispatches by HIR node kind. Pattern comparison records binding correspondences so later `Res::Local` paths can compare equal even when the names or `HirId`s differ. Expression comparison checks macro context first, attempts constant evaluation when type information is available, then matches on `ExprKind`. Binary comparisons handle commuted equality/inequality and reversed order comparisons, and only commute arithmetic/bitwise operators when typeck says the operand is primitive.

`check_ctxt` walks macro expansion contexts toward the evaluation context and rejects mismatched macro ancestry. For bang macros at the outermost expansion, it compares call-site tokens after filtering whitespace and comments. `reduce_exprkind` normalizes some block forms such as `{}` to `()` and `{ return x }` to `return x`. `SpanlessHash` follows similar recursive traversal and uses evaluated constants when possible; locals receive a constant hash because their equality depends on the inter-expression binding map.

## Dependencies

The file depends on rustc HIR node definitions, `LateContext`, `TypeckResults`, `SyntaxContext`, `DefKind`, `Res`, spans, lexer tokens, and rustc data structures such as `FxHasher`, `HirIdMap`, and `FxIndexMap`. Internal dependencies include `ConstEvalCtxt`, `macro_backtrace`, source span utilities, `sym`, and `tokenize_with_text`.

## Integration points

`lib.rs` re-exports `HirEqInterExpr`, `SpanlessEq`, `SpanlessHash`, and the public helper functions. Duplicate-expression, match-arm, branch-comparison, simplification, and suggestion lints can use these APIs to compare code while respecting binding renames, macro hygiene, constant folding, and side-effect restrictions. `PathCheck::Resolution` integrates with rustc name resolution so lints can treat different spellings of the same resolved item as equal.

## Risks

Equality and hashing must evolve together; if equal nodes hash differently, duplicate grouping callers can miss matches. Macro context handling is deliberately conservative and subtle, with risk of either equating different macro inputs or rejecting equivalent generated code. Type-check and constant-evaluation availability can change equality results. Some HIR variants are intentionally unsupported or weakly handled, such as closures for equality and several type forms, so this is structural lint equivalence rather than full semantic equivalence.

## Test/build signals

Strong test signals include Clippy UI coverage for duplicate branches, same match arms, macro-expanded expressions, renamed local bindings, cfg-disabled tokens, constant expression equality, path resolution mode, and ambiguous unsuffixed literals. Build failures are likely when rustc changes HIR enum variants, `ConstArgKind`, `TyKind`, span hygiene APIs, or lexer token shapes.
