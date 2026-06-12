# Research: sources/llvm-project/mlir/lib/Dialect/SMT/IR/SMTOps.cpp

## Purpose

`SMTOps.cpp` implements custom SMT operation behavior: parsing, printing, result naming, folding, inferred return types, and verifiers for solver regions, equality/distinct, bit-vector operations, constants, and quantifiers.

## Important APIs/data structures

- Constant ops: `BVConstantOp`, `BoolConstantOp`, and `IntConstantOp` provide result naming and folding to attributes.
- Region ops: `SolverOp::verifyRegions()` and `CheckOp::verifyRegions()` validate yielded values against op result types.
- Variadic comparison helpers: `EqOp` and `DistinctOp` share `parseSameOperandTypeVariadicToBoolOp()` and require at least two operands.
- Bit-vector ops: `ExtractOp::verify()`, `ConcatOp::inferReturnTypes()`, and `RepeatOp` parsing/building/verifying enforce width relationships.
- Quantifier ops: `ForallOp` and `ExistsOp` share `verifyQuantifierRegions()` and `buildQuantifier()`.

## Control Flow

Parsing helpers resolve operand lists with a single element type and produce `!smt.bool` results for equality-like ops. Bit-vector repeat parsing reads a positive repetition count, validates that result width fits in the type parameter range, and derives the output `BitVectorType`. Quantifier builders create the body region, add block arguments for bound variables, invoke a user callback, and emit `smt.yield`; optional pattern regions are built similarly.

Verifier flow checks region contracts first: solver/check results must match yielded operands, quantifier bodies must yield one boolean, and pattern regions must match body argument types. Pattern regions are walked to reject non-SMT operations and nested variable-binding operations. Quantifiers also reject simultaneous explicit patterns and `no_pattern`.

## Dependencies

The file depends on SMT operation headers, MLIR builders and op implementation utilities, and LLVM `APSInt`. It uses SMT type predicates from `SMTTypes.cpp` through public headers and includes generated operation classes at the end.

## Integration Points

These implementations back the generated SMT ODS operation declarations and are linked into `MLIRSMT`. They integrate with MLIR parsing/printing, folding, region verification, and inferred type interfaces.

## Risks

Width arithmetic in `RepeatOp::parse()` must avoid overflow before creating `BitVectorType`. Quantifier pattern verification is intentionally restrictive; relaxing it without solver semantics can admit invalid triggers. Region yield/result mismatches can create invalid IR that later transformations may assume is well-typed.

## Test/build signals

Tests should cover assembly round trips for constants, equality/distinct operand typing, repeat count overflow and width derivation, extract out-of-range rejection, solver/check region yield contracts, and quantifier pattern constraints. Build signal is successful generation and compilation of `SMT.cpp.inc`.
