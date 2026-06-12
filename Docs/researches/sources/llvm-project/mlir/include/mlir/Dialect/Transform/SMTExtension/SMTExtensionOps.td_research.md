# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/SMTExtension/SMTExtensionOps.td

## Purpose
Declares the SMT-based Transform dialect operation for constraining symbolic parameter values.

## Important APIs/data structures
Defines `transform.smt.constrain_params` as `ConstrainParamsOp` in C++ namespace `mlir::transform::smt`. It implements `TransformOpInterface` and `MemoryEffectsOpInterface` and has a single block implicitly terminated by `mlir::smt::YieldOp`.

## Control flow
Operands are transform params mapped to SMT-typed block arguments. The SMT region expresses constraints and yields SMT variables that become transform param results. The documented current interpreter semantics always fail until solver integration is provided.

## Dependencies
Includes Transform dialect/interfaces and side-effect interfaces. The generated C++ header includes SMT dialect ops for the region terminator and body operations.

## Integration points
Connects transform parameter tuning/search workflows to SMT-style constraints, with future integration expected for solver-backed satisfiability.

## Risks
The op currently documents a TODO where operational semantics always fail, so users may expect solver behavior that is not implemented. Verifier must keep operand/result and SMT region types aligned.

## Test/build signals
Tests should cover parsing, verifier errors for region argument/result mismatches, and the current failure behavior until solver hooks are implemented.
