# Research: sources/llvm-project/mlir/include/mlir/Interfaces/VectorInterfaces.td

## Purpose
This TableGen file defines interfaces for MLIR operations that operate on vectors. It covers vector unrolling and vector transfer operations, especially reads and writes between vectors and shaped tensor or memref bases.

## Important APIs/Data Structures
- `VectorUnrollOpInterface::getShapeForUnroll` returns the vector shape used to compute an unroll ratio, defaulting to the single result vector shape.
- `VectorTransferOpInterface` exposes transfer attributes and operands: in-bounds attr, permutation map attr, base shaped value, vector value/type, indices, optional mask, and update hooks.
- Shared helper methods compute in-bounds booleans, leading shaped rank, mask type, shaped type, transfer rank, broadcast/out-of-bounds presence, dimension in-bounds status, zipped result/index iteration, and accessed transfer chunk shape.

## Control Flow
Unrolling transforms query `getShapeForUnroll` to decide whether an op can be split to a target vector shape. Transfer-folding or base-update patterns inspect the base, indices, permutation map, and in-bounds data, call `mayUpdateStartingPosition`, and then use `updateStartingPosition` to mutate the op in place through a rewriter.

## Dependencies
The file includes `mlir/IR/OpBase.td` and uses generated C++ types from `VectorInterfaces.h`. It depends on affine expressions and maps, vector and shaped types, boolean attributes, value ranges, and rewriter mutation APIs.

## Integration Points
`vector.transfer_read` and `vector.transfer_write` are the primary implementers. Generic transformations use the interface to reason about broadcasts, nested vector dimensions, subview folding, in-bounds annotations, masks, and permutation maps without depending on concrete vector dialect op classes.

## Risks
The interface documents undefined behavior if starting indices or in-bounds annotations are incorrect. Updating a transfer base must preserve element type, transfer rank, vector semantics, and in-bounds validity. Flattened nested vector dimensions are not represented in the permutation map, so consumers must use the transfer rank helpers rather than raw vector rank.

## Test/Build Signals
Tests should cover unroll shape discovery, transfer broadcasts, masked and unmasked transfers, out-of-bounds dimensions, leading shaped dimensions, base/index/permutation updates, and accessed chunk computation. ODS generation and vector dialect compilation validate signatures.
