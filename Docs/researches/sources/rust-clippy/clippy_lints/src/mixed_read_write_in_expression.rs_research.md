# Research: sources/rust-clippy/clippy_lints/src/mixed_read_write_in_expression.rs

## Purpose
Implements two lints: `DIVERGING_SUB_EXPRESSION`, which reports diverging calls/control-flow embedded in confusing expression positions, and `MIXED_READ_WRITE_IN_EXPRESSION`, which reports reads and writes of the same local where evaluation order affects observed behavior.

## Important APIs/Data Structures
`EvalOrderDependence` is the pass. `DivergenceVisitor` walks expression subtrees looking for never-returning calls, returns, breaks, and continues in non-top-level positions. `ReadVisitor` tracks the local `HirId`, write expression, and highest expression already inspected. `StopEarly` controls ancestor traversal.

## Control Flow
`check_expr` detects assignments or assignment operations to a local and walks up parent HIR nodes, inspecting sibling expressions in ancestors where evaluation order between subexpressions matters. `ReadVisitor` reports reads of the same local unless they are assignment LHS positions, and stops inside closures or address-of expressions to avoid false positives. `check_stmt` runs `DivergenceVisitor` on let initializers and statement expressions, while the visitor avoids top-level match arms, closures, ifs, loops, and block contexts where divergence is clearer or separately linted.

## Dependencies
The file depends on rustc HIR visitors, parent expression lookup, macro detection for `todo!`, diagnostic symbols, type checking for never-returning functions/methods, and Clippy utilities for local resolution.

## Integration Points
The pass registers both lints together because they concern confusing expression evaluation. It integrates with macro diagnostics to avoid reporting `todo!` as a diverging subexpression.

## Risks
The evaluation-order lint intentionally uses a conservative model of which HIR parents have potentially confusing operand ordering. It may miss odd cases involving address-taking or closures. The divergence lint depends on type information for never-returning function calls and can miss macro or indirect divergence.

## Test/Build Signals
Tests should cover binary/call/tuple/index/struct operands with read/write interleavings, assignment LHS suppression, closures, address-of false negatives, short-circuit operators, diverging calls, panic-like control flow, match arms, and `todo!` suppression.
