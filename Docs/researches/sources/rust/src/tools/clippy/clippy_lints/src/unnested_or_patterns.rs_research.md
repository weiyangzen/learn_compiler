# Research: sources/rust/src/tools/clippy/clippy_lints/src/unnested_or_patterns.rs

## Purpose
This early lint rewrites repeated constructor alternatives in or-patterns into nested or-patterns, e.g. `Some(0) | Some(1)` to `Some(0 | 1)`.

## Important APIs/Data Structures
The pass is `UnnestedOrPatterns { msrv }`. Core helpers include `lint_unnested_or_patterns`, `remove_all_parens`, `insert_necessary_parens`, `unnest_or_patterns`, `transform_with_focus_on_idx`, `extend_with_struct_pat`, `extend_with_matching_product`, `drain_matching`, and `eq_pre_post`.

## Control Flow
The pass runs on match arms, let expressions, parameters, and locals when MSRV supports or-patterns. It clones a candidate pattern, removes inner parentheses, bottom-up transforms repeated constructors by merging differing subpatterns into nested `Or` nodes, reinserts required parentheses for syntax precedence, pretty-prints the transformed pattern, and suggests replacement.

## Dependencies
It depends on rustc AST mutation visitors, Clippy AST equality utilities, MSRV stack handling, pretty-printing, `ThinVec`, and early lint diagnostics.

## Integration Points
This is an `EarlyLintPass` because it rewrites AST patterns before HIR lowering. It uses `extract_msrv_attr!` so item-level MSRV attributes influence linting.

## Risks
The transformation is syntactic and must preserve pattern semantics, binding identity, field names, rest patterns, reference mutability, and precedence. Pretty-printing can alter formatting even when semantically equivalent.

## Test/Build Signals
Tests should cover tuple, tuple-struct, struct, slice, box, ref-mut, binding-at, nested ors, parenthesized patterns, rest patterns, shorthand fields, immutable ref suppression, MSRV gating, and let top-level paren constraints. Build risk is high around rustc AST pattern representations.
