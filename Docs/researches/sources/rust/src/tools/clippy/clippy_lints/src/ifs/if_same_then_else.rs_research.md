# Research: sources/rust/src/tools/clippy/clippy_lints/src/ifs/if_same_then_else.rs

## Purpose
This file implements `IF_SAME_THEN_ELSE`, reporting adjacent `if`/`else if`/`else` blocks that are structurally identical.

## Important APIs/Data Structures
`check` receives normalized condition and block slices. It uses `SpanlessEq::eq_block` under root syntax context and `higher::has_let_expr` to avoid linting conditions containing let expressions.

## Control Flow
The function walks adjacent block pairs with `array_windows`, comparing each pair. If blocks are equal and neither the current nor next condition contains a let expression, it emits a diagnostic on the first block with a note pointing at the matching block. The return value indicates whether all compared pairs were equal.

## Dependencies
It depends on HIR `Block`/`Expr`, `SpanlessEq`, `has_let_expr`, and Clippy diagnostics.

## Integration Points
`ifs/mod.rs` uses the boolean return to suppress `BRANCHES_SHARING_CODE` when every branch body is the same, avoiding redundant diagnostics.

## Risks
The comparison is spanless and structural, so it can intentionally ignore formatting differences but may not capture semantic side effects of pattern-let conditions. Let-expression conditions are skipped to avoid changing scoping or pattern semantics.

## Test/Build Signals
Tests should include identical adjacent branches, partially identical chains, let-chain conditions, macro spans via caller module, and interactions with branch-sharing diagnostics.
