# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/IR/AffineOps.h

## Purpose
Declares Affine dialect C++ utilities and includes generated dialect/op classes.

## Important APIs/data structures
Top-level utilities validate affine dims/symbols/scopes, canonicalize maps/sets with operands, build composed affine apply/min/max ops, and fully compose affine maps. Generated classes are included from `AffineOpsDialect.h.inc` and `AffineOps.h.inc`. Additional helpers identify induction variables, build affine loop nests, and model `AffineBound`.

## Control flow
Builders and analysis utilities compose affine.apply chains, simplify operands, and construct loops. `AffineBound` provides a non-owning view over a loop bound map and operand range.

## Dependencies
Includes affine memory interfaces, Arith, static value utilities, builders, affine maps, and control-flow/loop-like interfaces.

## Integration points
This is the central C++ API for Affine IR users, pass implementations, analyses, canonicalizers, and Transform dialect extensions.

## Risks
Many helpers mutate maps and operand vectors in place, so callers must preserve operand/map alignment. `AffineBound` references operands owned by an `AffineForOp` and must not outlive the operation or structural changes.

## Test/build signals
Compilation verifies generated include availability. Parser/printer, verifier, canonicalization, builder, and folding tests for Affine ops exercise this header's generated and manual APIs.
