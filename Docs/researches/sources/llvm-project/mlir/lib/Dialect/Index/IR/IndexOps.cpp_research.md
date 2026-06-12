# Research: sources/llvm-project/mlir/lib/Dialect/Index/IR/IndexOps.cpp

## Purpose
Implements Index dialect operation registration, constant materialization, folding, canonicalization, cast compatibility, comparison folding, and assembly result naming.

## Important APIs/data structures
Key methods include `IndexDialect::registerOperations`, `IndexDialect::materializeConstant`, folds for arithmetic/bitwise/division/cast/compare ops, `canonicalizeAssociativeCommutativeBinaryOp`, `foldBinaryOpUnchecked`, `foldBinaryOpChecked`, `foldCastOp`, `compareIndices`, and `foldCmpOfMaxOrMin`.

## Control Flow
Constant folding distinguishes operations whose truncation behavior is target-width independent from those requiring 64-bit and 32-bit consistency checks. Arithmetic ops fold constants and identities; associative-commutative ops combine nested RHS constants; casts fold only when index-width ambiguity is safe; comparisons fold constants, compare identical operands, and simplify subtraction compared with zero.

## Dependencies
Depends on Index attrs/dialect/ops, builders, matchers, pattern rewriting, integer range utilities, LLVM small strings, and type switching.

## Integration Points
These folds and canonicalizations are consumed by MLIR canonicalizer and folder infrastructure. Constant materialization supports dialect-wide creation of `index.constant` and boolean constants.

## Risks
Index values may be 32-bit or 64-bit at lowering time, so folds must preserve both-width semantics. Division by zero and shift amounts >= 32 are intentionally not folded. Incorrect checked folding can introduce target-dependent miscompiles.

## Test/build signals
Tests should cover each fold, checked-vs-unchecked width behavior, casts to/from index, comparison canonicalization, min/max comparison folding, constant materialization, and generated op inclusion.
