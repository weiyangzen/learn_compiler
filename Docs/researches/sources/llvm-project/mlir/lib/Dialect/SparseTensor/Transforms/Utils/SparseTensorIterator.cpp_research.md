# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/Utils/SparseTensorIterator.cpp

## Purpose

This file implements sparse tensor level and iterator utilities used by sparse tensor transforms. It turns sparse tensor level metadata into small code-generation objects that can emit MLIR operations for traversing dense, batch, compressed, loose-compressed, singleton, and n:m levels, plus higher-level wrappers for slicing, padding, duplicate removal, and non-empty subsection traversal.

## Important APIs/data structures

- `SparseTensorLevel` subclasses model storage formats: `DenseLevel`, `BatchLevel`, `CompressedLevel`, `LooseCompressedLevel`, `SingletonLevel`, and `NOutOfMLevel`.
- `SparseIterator` subclasses implement traversal state and code emission: `TrivialIterator`, `DedupIterator`, `FilterIterator`, `PadIterator`, `NonEmptySubSectIterator`, and `SubSectIterator`.
- `SparseIterationSpace` materializes a multi-level iteration space from tensor metadata or serialized values and exposes `extractIterator`.
- Factory functions build public objects declared in the header: `makeSparseTensorLevel`, `makeSimpleIterator`, `makeSynLevelAndIterator`, `makeSlicedLevelIterator`, `makePaddedIterator`, `makeNonEmptySubSectIterator`, and `makeTraverseSubSectIterator`.
- File-local macros such as `CMPI`, `C_IDX`, `ADDI`, `YIELD`, and `SELECT` centralize MLIR arithmetic and SCF emission patterns.

## Control Flow

Level objects provide `peekRangeAt` and `peekCrdAt` primitives. Dense and batch levels synthesize ranges from sizes; compressed and loose-compressed levels load position bounds; singleton and n:m levels derive narrow coordinate ranges directly from parent positions.

Iterator initialization flows through `SparseIterator::genInit`, which optionally emits debug-interface placeholder operations, inherits batch coordinates from a parent iterator, then dispatches to `genInitImpl`. Normal traversal uses `genNotEnd`, `deref`, `forward`, and `locate`; debug mode similarly replaces these with synthetic named operations.

`TrivialIterator` handles unique or random-access traversal with one cursor value. `DedupIterator` handles non-unique levels with two cursor values and computes segment highs by scanning duplicate coordinates in an `scf.while`. `FilterIterator` wraps another iterator, maps between sliced coordinates and wrapped coordinates, and skips coordinates outside offset/stride/size constraints. `PadIterator` adjusts bounds and coordinates for low/high padding and tracks an `inPadZone` flag for padded random-access levels. `NonEmptySubSectIterator` and `SubSectIterator` build and traverse subsection metadata, using a temporary memref cache for sparse subsection cursor tuples.

## Dependencies

The implementation includes its own header and `CodegenUtils.h`, plus MLIR memref, SCF, and tensor dialect headers. It emits `arith`, `scf`, `memref`, sparse tensor, and tensor operations. It also depends on sparse tensor type helpers such as `getSparseTensorType`, `LvlOp`, `ToPositionsOp`, `ToCoordinatesOp`, `LevelType`, and `SparseEmitStrategy` from the surrounding sparse tensor APIs.

## Integration Points

The factories are the main integration surface for sparse transform code that needs iterator objects. `SparseIterationSpace::fromValues` and `toValues` support passing iteration-space state through generated IR types. `SparseIterator::serialize` and `deserialize` support subsection caching and loop-carried iterator state. The debug-interface strategy provides an alternate emission mode where iterator methods become named placeholder operations.

## Risks

Many branches are guarded by `assert` or `llvm_unreachable`, so unsupported combinations fail hard in debug builds and may be undefined in release builds if callers violate assumptions. Padding support is incomplete for several level kinds, with explicit `assert(!inPadZone && "Not implemented")` paths. Non-empty subsection support has an unimplemented same-level parent case. Random-access iterators must use `locate`, while non-random iterators must use `forward`; mixing those paths is guarded by assertions. The implementation relies on unsigned index arithmetic for offsets, stride filtering, and sentinel `C_IDX(-1)`, so boundary behavior depends on the surrounding sparse lowering invariants.

## Test/build signals

This file is not listed in the sparse tensor `Utils/CMakeLists.txt` from this work item; it is a transform utility implementation and must be built by the transform utility target that owns `Transforms/Utils`. Local build coverage should exercise sparse tensor transform code paths that instantiate all iterator factories, including non-unique levels, slices, padding, and non-empty subsection traversal. Useful runtime signals are successful MLIR generation using `scf.if`, `scf.while`, `scf.for`, `memref.load/store`, and sparse tensor buffer access operations without verifier failures.
