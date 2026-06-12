# Research: sources/rust-clippy/clippy_lints/src/ifs/if_same_then_else.rs

## Purpose

`if_same_then_else.rs` detects adjacent if/else blocks with identical bodies, a likely copy/paste mistake.

## Important APIs/Data Structures

The public helper is `check(cx, conds, blocks) -> bool`. It uses `SpanlessEq` for block comparison and `has_let_expr` to avoid linting if-let condition patterns where bindings can change semantics.

## Control Flow

The helper walks adjacent block windows from an if/else chain. When two neighboring blocks are spanlessly equal and neither relevant condition contains a let expression, it reports `IF_SAME_THEN_ELSE` on the first block with a note pointing at the matching block. The returned boolean tracks whether all compared blocks were equal.

## Dependencies

Dependencies include Clippy spanless equality, diagnostics, higher-level let-expression detection, HIR blocks/expressions, late lint context, and root syntax context.

## Integration Points

It is called by `ifs/mod.rs` after condition-duplicate checks and before branch-sharing analysis, because all-identical bodies should suppress the move-shared-code lint.

## Risks

Risk is mostly false positives when identical bodies are intentional or when let-condition bindings make identical-looking blocks different in meaning. The let-expression guard reduces the latter.

## Test/Build Signals

Tests should cover two-branch equality, else-if chains, all blocks same vs partial equality, let conditions, macro expansions handled by caller, and interaction with branch-sharing suppression.
