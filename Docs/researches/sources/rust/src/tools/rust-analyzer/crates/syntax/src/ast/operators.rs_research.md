# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ast/operators.rs

## Purpose
This file defines syntax-independent operator enums for Rust unary, binary, arithmetic, logical, comparison, assignment, and range operators. The header notes that these data-less types deliberately do not know about AST, allowing reuse by both AST and HIR layers.

## Important APIs/Data Structures
- `RangeOp`: `Exclusive` for `..` and `Inclusive` for `..=`.
- `UnaryOp`: `Deref`, `Not`, and `Neg`.
- `BinaryOp`: `LogicOp`, `ArithOp`, `CmpOp`, and `Assignment { op: Option<ArithOp> }`.
- `LogicOp`: `And` and `Or`.
- `CmpOp`: equality with `negated` flag, and ordering comparison with `Ordering` plus `strict`.
- `Ordering`: `Less` and `Greater`.
- `ArithOp`: add, multiply, subtract, divide, remainder, shifts, and bitwise operators.
- `Display` implementations render operators back to Rust token text.

## Control Flow
There is no parser traversal in this file. Control flow is limited to `match` expressions in `Display` implementations. `BinaryOp::Assignment` renders an optional arithmetic operator first and then appends `=`, which covers both `=` and compound assignments such as `+=`.

## Dependencies
- Only depends on `std::fmt`.
- Consumed by AST extension code and precedence logic in `prec.rs`.

## Integration Points
- `prec.rs` maps `BinaryOp` variants into precedence levels and binding powers.
- Generated/extension AST APIs expose parsed operator kinds through these enums.
- HIR or semantic layers can reuse these enums without depending on concrete AST nodes.
- `make.rs` uses `Display` output when constructing binary expressions.

## Risks
- Adding a Rust operator requires updating this enum set and every downstream mapping, especially precedence and AST extraction code.
- `Display` is token-text oriented and does not encode spacing or context.
- Compound assignment is modeled only for arithmetic operators plus plain assignment; any language expansion needs careful representation changes.

## Test/Build Signals
- Compile failures in exhaustive matches are useful when enum variants change.
- Precedence tests and AST operator extraction tests should catch mismatches between parsed tokens and operator enums.
- Constructor tests using `expr_bin_op` can reveal incorrect `Display` output.
