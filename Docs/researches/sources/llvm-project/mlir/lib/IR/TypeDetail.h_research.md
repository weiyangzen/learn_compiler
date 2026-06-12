# Research: sources/llvm-project/mlir/lib/IR/TypeDetail.h

## Purpose
`TypeDetail.h` defines private storage classes and helper declarations for builtin MLIR type uniquing. It is included by context/type implementation files rather than exposed as a public API.

## Important APIs/data structures
- `detail::IntegerTypeStorage` stores integer width and signedness in bitfields and defines the uniquing key, hash, equality, construction, and key extraction.
- `detail::FunctionTypeStorage` stores input/result counts and a contiguous copied array of input and result `Type`s.
- `detail::TupleTypeStorage` uses LLVM `TrailingObjects` to store an arbitrary list of element types after the storage object.
- Memory-space helper declarations include `isSupportedMemorySpace`, `wrapIntegerMemorySpace`, `skipDefaultMemorySpace`, and deprecated `getMemorySpaceAsInt`.

## Control Flow
Each storage class defines how the `StorageUniquer` compares and constructs instances. Integer storage constructs directly from the key. Function storage concatenates input and result ranges into allocator-owned memory and records counts. Tuple storage allocates enough bytes for trailing type entries, placement-news the header, and copies elements into trailing storage.

## Dependencies
The header depends on affine maps, builtin types, `MLIRContext`, operation support, `TypeRange`, LLVM bit utilities, and LLVM trailing objects. It relies on MLIR `TypeStorage`, `TypeStorageAllocator`, and `TypeRange` definitions from included headers.

## Integration Points
`MLIRContext.cpp` and builtin type implementations use these storage classes when registering and uniquing `IntegerType`, `FunctionType`, and `TupleType`. Memory-space helpers support shaped/memref-like type implementations that accept either legacy integer memory spaces or attribute-based memory spaces.

## Risks
Storage layout must remain stable with the public type APIs and the storage uniquing keys. `IntegerTypeStorage` packs signedness into two bits, so enum growth would require layout changes. Function storage assumes copied type arrays outlive the storage through allocator ownership. Tuple trailing-object allocation must match element count exactly. The deprecated memory-space conversion helpers represent an API migration surface.

## Test/build signals
Signals include builtin type uniquing tests for integer/function/tuple types, allocator/lifetime stress under ASan, memory-space compatibility tests, and successful builds of files that include private type details. ABI or enum changes should be checked against storage size and key semantics.
