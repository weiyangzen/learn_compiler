# Research: sources/llvm-project/mlir/lib/ExecutionEngine/SparseTensorRuntime.cpp

## Purpose
This file exposes a C ABI for MLIR-generated code and external runtimes to create, inspect, mutate, read, write, and destroy sparse tensor storage. It bridges MLIR memref descriptors and opaque `SparseTensorStorage` C++ objects.

## Important APIs/data structures
The key public entry point is `_mlir_ciface_newSparseTensor`, which dispatches over position, coordinate, and value primary types plus an `Action`. Other exported APIs alias positions, coordinates, coordinates buffers, and values into one-dimensional memrefs; perform lexicographic and expansion insertion; query level/dimension sizes; manage readers/writers; and delete tensors. Helpers include `ASSERT_NO_STRIDE`, `MEMREF_GET_USIZE`, `MEMREF_GET_PAYLOAD`, and `aliasIntoMemref`.

## Control Flow
Creation first validates all metadata memrefs, extracts dimension/level sizes and mappings, normalizes `kIndex` overhead to `kU64`, and uses macro-generated type cases to call `newEmpty`, reader-based construction, buffer packing, or in-place COO sorting. Accessor macros downcast opaque tensors to concrete `SparseTensorStorage<P,C,V>` and alias internal vectors into MLIR memrefs without copying. Reader/writer functions allocate sparse tensor file helpers and expose metadata such as nonzero count and filenames.

## Dependencies
The implementation is guarded by `MLIR_CRUNNERUTILS_DEFINE_FUNCTIONS` and depends on `SparseTensorRuntime.h`, `SparseTensor/ArithmeticUtils.h`, `COO.h`, `File.h`, and `Storage.h`. It uses `StridedMemRefType` from runner utilities and macro enumerations from sparse tensor runtime headers.

## Integration Points
Generated sparse tensor code calls these symbols through `_mlir_ciface_` conventions. The file integrates file readers from `File.cpp`, storage definitions from `Storage.cpp`, and templated storage constructors/accessors from sparse tensor headers. It is the main dynamic bridge between MLIR lowering choices, runtime storage formats, and benchmark/test input files.

## Risks
The type-dispatch matrix is large and macro-driven, so missing type cases surface as runtime exits. Returned memrefs alias storage-owned vectors, so users must not outlive or mutate storage in incompatible ways. Metadata memrefs must be contiguous one-dimensional buffers. Many errors use `assert`, `fprintf`, `exit`, or `abort`, making this a testing/runtime utility rather than a recoverable library API.

## Test/build signals
Tests should cover all supported primary value families, multiple overhead widths, empty creation, file-reader creation, packed-buffer creation, sort-in-place, aliasing of positions/coordinates/values, lex/exp insertion, get-next/out-next paths, reader/writer lifecycle, and deletion. Build confidence depends on the macro-generated declarations in `SparseTensorRuntime.h` matching this implementation.
