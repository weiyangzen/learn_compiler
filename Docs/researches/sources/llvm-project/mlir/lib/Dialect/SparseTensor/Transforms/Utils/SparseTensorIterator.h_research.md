# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/Utils/SparseTensorIterator.h

## Purpose

This header declares the sparse tensor iteration abstraction used by sparse tensor transforms. It separates storage-level range/coordinate queries from iterator traversal, serialization, and wrapper construction, giving lowering code a uniform way to generate loops over sparse and dense sparse-tensor levels.

## Important APIs/data structures

- `SparseTensorLevel` is the abstract base for one tensor level. It exposes `peekCrdAt`, `peekRangeAt`, `collapseRangeBetween`, `getLevel`, `getLT`, `getSize`, `getLvlBuffers`, and `isUnique`.
- `IterKind` identifies concrete and wrapper iterator categories: trivial, dedup, subsection, non-empty subsection, filter, and pad.
- `SparseIterationSpace` owns a vector of `SparseTensorLevel` objects and a bound pair, supports construction from tensor metadata or serialized values, and emits values with `toValues`.
- `SparseIterator` is the abstract traversal base. It tracks tensor id, level id, current coordinate, batch coordinates, cursor values, and sparse emission strategy. It declares `genInitImpl`, `forwardImpl`, `locateImpl`, `genNotEndImpl`, `derefImpl`, `getCurPosition`, `genForCond`, `genWhileCond`, `forwardIf`, and `linkNewScope`.
- Public factories construct levels, simple iterators, synthetic levels, sliced iterators, padded iterators, and subsection iterators.

## Control Flow

Clients construct a `SparseTensorLevel` or `SparseIterationSpace`, then extract or create a `SparseIterator`. The iterator is initialized with an optional parent using `genInit`, queried for end state with `genNotEnd`, dereferenced with `deref`, and moved with `forward` or `locate` depending on whether it is random-accessible. Loop builders can use `genForCond` for coordinate-based random-access loops or `genWhileCond` and `linkNewScope` for while-loop cursor state.

Serialization is deliberately partial: base `serialize` and `deserialize` are unsupported unless a derived iterator implements them. This matters for subsection iterators, which cache wrapped iterator cursor states.

## Dependencies

The header includes sparse tensor IR and sparse tensor transform pass declarations. Its types use core MLIR classes such as `OpBuilder`, `Location`, `Value`, `ValueRange`, `Type`, `TypeRange`, and LLVM containers. It names sparse-specific types such as `Level`, `LevelType`, `IterSpaceType`, `IteratorType`, and `SparseEmitStrategy`.

## Integration Points

The class declarations are consumed by transform utilities that need to abstract sparse traversal without hardcoding storage formats. `SparseIterationSpace::fromValues` and `SparseIterator::fromValues` are reconstruction hooks for iterator state represented as MLIR values. The factory functions are the stable entry points implemented in the `.cpp` file and used by sparse loop generation.

## Risks

The header encodes strong ownership and mutation assumptions: levels and iterators are non-copyable, wrappers share cursor storage with wrapped iterators, and `linkNewScope` is invalid for random-access iterators. Several APIs are virtual but intentionally unsupported by default, so derived classes must implement serialization, locating, or range collapsing only when valid. Comments note known incomplete migration from `SparseTensorLevel` to `SparseIterationSpace`.

## Test/build signals

Compile-time signals include successful inclusion by sparse transform utilities and consistent declarations with `SparseTensorIterator.cpp`. Behavioral tests should cover iterator initialization, cursor serialization, random-access location, non-random forwarding, batch coordinate inheritance, subsection creation, and debug-interface emission strategy.
