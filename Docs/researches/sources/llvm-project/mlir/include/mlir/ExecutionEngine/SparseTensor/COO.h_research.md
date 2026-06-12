# Research: sources/llvm-project/mlir/include/mlir/ExecutionEngine/SparseTensor/COO.h

## Purpose

`COO.h` defines an in-memory coordinate-format sparse tensor representation used as an intermediate while reading or constructing sparse tensors.

## Important APIs and Data Structures

`Element<V>` stores a non-owning pointer to coordinates plus a value. `ElementLT<V>` compares elements lexicographically by rank. `SparseTensorCOO<V>` owns dimension sizes, a vector of elements, a shared coordinate pool, and an `isSorted` flag. Public methods expose rank, dimensions, elements, comparator, `add`, and `sort`.

## Control Flow

Construction validates non-trivial positive dimensions and optionally reserves capacity. `add` appends coordinates to the shared pool, fixes existing coordinate pointers if vector reallocation moved the pool, updates the sorted flag, and appends the new element. `sort` lexicographically orders elements when needed.

## Dependencies

It depends on standard algorithms, assertions, integer types, functional utilities, and vectors.

## Integration Points

Sparse tensor file readers create COO tensors before handing them to `SparseTensorStorage::newFromCOO`. Level/dimension mappings from `MapRef` can transform input coordinates before insertion.

## Risks

Elements store raw pointers into a vector, so reallocation fix-up is critical. Incorrect initial capacity increases pointer-fix overhead. Duplicate coordinates are allowed with unspecified relative order after sorting. Rank-zero or zero-sized dimensions are intentionally rejected.

## Test/Build Signals

Signals include COO construction tests, coordinate bounds assertions, add/sort lexicographic ordering tests, pointer stability tests across reallocations, and file-reader tests that convert COO into sparse tensor storage.
