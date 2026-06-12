# Research: sources/rust/src/tools/clippy/clippy_lints/src/mixed_read_write_in_expression.rs

## Purpose
Implements `DIVERGING_SUB_EXPRESSION` and `MIXED_READ_WRITE_IN_EXPRESSION`, flagging confusing diverging subexpressions and reads whose ordering relative to writes depends on expression evaluation order.

## Important APIs/Data Structures
`DivergenceVisitor` detects diverging subexpressions. `ReadVisitor` tracks the local variable written, the write expression, and the highest expression already examined. `StopEarly` controls ancestor walking for read/write checks.

## Control Flow
`check_stmt` runs divergence checks on let initializers and expression statements. `check_expr` starts read/write analysis from assignments to locals. `check_for_unsequenced_reads` walks ancestors until a function boundary or closure, checking only expression kinds where sibling evaluation order matters. `ReadVisitor` emits on reads of the same local outside assignment position.

## Dependencies
Uses HIR visitors, parent expression lookup, macro detection, diagnostic items for `todo!`, type checking for `!` return types, and rustc expression kinds.

## Integration Points
Registered as `EvalOrderDependence` over two lints and runs as a late pass on statements and expressions.

## Risks
The lint intentionally excludes many sequenced constructs and closures to avoid false positives. Rust evaluation order is specified, so this is readability-oriented and can flag intentional code.

## Test/Build Signals
Tests should cover assignments inside operands, method/function calls, arrays/tuples/structs, short-circuiting booleans, closures, address-of cases, diverging calls, panic/todo macros, match arms, blocks, breaks, continues, and returns.
