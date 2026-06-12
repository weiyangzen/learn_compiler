# Research: sources/llvm-project/mlir/include/mlir/Dialect/Traits.h

## Purpose
Declares common MLIR dialect traits and broadcast utility APIs that are shared outside core MLIR IR definitions.

## Important APIs/Data Structures
`mlir::OpTrait::util` declares `getBroadcastedShape`, `staticallyKnownBroadcastable` overloads, and `getBroadcastedType`. `ResultsBroadcastableShape<ConcreteType>` is an operation trait whose verifier delegates to `impl::verifyCompatibleOperandBroadcast`.

## Control Flow
The file only declares the out-of-line verifier and utility functions. Runtime verification occurs when an operation with `ResultsBroadcastableShape` is verified; it checks operand/result broadcast compatibility using NumPy/TensorFlow-like semantics for static and unknown dimensions.

## Dependencies
Depends on `mlir/IR/OpDefinition.h`. The declarations use MLIR `Operation`, `Type`, `LogicalResult`, `ArrayRef`, and `SmallVectorImpl`.

## Integration Points
Dialects can attach `ResultsBroadcastableShape` to elementwise or broadcasting operations. Utility functions can be used by type inference and verifiers to compute result shapes or determine static broadcast safety. TOSA elementwise behavior and conversion helpers align with these broadcasting concepts.

## Risks
Broadcast semantics around unknown dimensions are subtle: `getBroadcastedShape` may accept unknown dimensions where static success is not guaranteed, while `staticallyKnownBroadcastable` is intentionally more conservative. Misusing one for the other can produce either false verifier acceptance or overly conservative rewrites.

## Test/Build Signals
Build signals include successful linkage against the out-of-line implementation. Behavioral tests should cover broadcasting with equal ranks, rank prepending, dimensions of one, dynamic dimensions, incompatible static dimensions, and result type element-type override behavior.
