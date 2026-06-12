# Research: sources/llvm-project/mlir/lib/Interfaces/IndexingMapOpInterface.cpp

## Purpose
This file implements verification for operations that expose affine indexing maps for operands. It checks operand type support, map arity, symbol use, invertibility, and static shape consistency.

## Important APIs/data structures
`IndexingMapOpInterface::verifyImpl` is the main API. It uses `AffineMap`, `OpOperand`, shaped type classes, `getIndexingMapsArray`, `getMatchingIndexingMap`, `getStaticOperandShape`, `getShapesToLoopsMap`, and `getLoopsToShapesMap`.

## Control Flow
Verification first requires one indexing map per operand. Each operand type is checked: scalars are rank 0, vectors are allowed, memrefs/tensors must be ranked, and other shaped types are rejected. Each map must have no symbols and result rank matching operand rank. The combined shapes-to-loops map must invert. For fully static inferred loop ranges, it composes start/end ranges through each map to verify indices stay within operand bounds.

## Dependencies
It depends on `IndexingMapOpInterface.h`, affine map APIs, shaped type classes, and generated interface definitions.

## Integration Points
Linalg-like and tensor/memref indexing operations use this interface to describe how loop dimensions map to operand dimensions. Transformations can rely on verified maps for loop-space reasoning.

## Risks
Static boundary checking is intentionally conservative for complex affine expressions and dynamic dimensions. The verifier rejects symbols entirely, so operations requiring symbolic indexing need a different contract.

## Test/build signals
Signals include verifier tests for map count, unranked operands, non-invertible maps, symbol use, rank mismatches, and static shape boundary failures.
