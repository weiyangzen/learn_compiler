# Research: sources/llvm-project/mlir/lib/IR/AttributeDetail.h

## Purpose

`AttributeDetail.h` defines private storage classes for MLIR builtin attribute implementations, especially dense elements, strings, and distinct attributes. These storages provide uniquing keys, hashing, allocator-backed copies, and thread-safe allocation where uniqueness-by-address is required.

## Important APIs/data structures

- `getDenseElementBitWidth(Type)` obtains the dense-storage bit width from `DenseElementType`.
- `DenseElementsAttributeStorage` stores a `ShapedType`.
- `DenseTypedElementsAttrStorage` stores raw byte data for dense numeric/custom element attributes and has a `KeyTy` of shaped type, data, and precomputed hash.
- `DenseStringElementsAttrStorage` stores allocator-owned `StringRef` entries and string bytes, with similar key/hash logic.
- `StringAttrStorage` stores string value, type, and referenced dialect pointer; it exposes `initialize(MLIRContext *)`.
- `DistinctAttrStorage` stores the referenced attribute and uses the storage address as the distinct identity.
- `DistinctAttributeUniquer` always allocates fresh `DistinctAttrStorage` and initializes abstract attribute metadata.
- `DistinctAttributeAllocator` wraps a `BumpPtrAllocator` with a `std::mutex`.

## Control Flow

Dense typed/string storage key creation detects empty data and splat data. For non-splat data, it hashes the first element and then combines the remaining non-splat suffix, allowing all-splat input to canonicalize to a single stored element. `construct` methods copy data into attribute allocator memory with 64-bit alignment. String element construction lays out a contiguous `StringRef` array followed by copied string bytes.

Distinct attribute creation bypasses normal uniquing: `DistinctAttributeUniquer::get` allocates every time, initializes the abstract attribute for `DistinctAttr`, and returns a handle whose identity is the fresh storage address. The allocator serializes allocation for thread safety.

## Dependencies

This header depends on MLIR affine maps, attribute support, builtin attributes/types/type interfaces, integer sets, and `MLIRContext`; it uses LLVM `APFloat` and `BumpPtrAllocator`, plus `<mutex>`. Dense storage also uses MLIR shaped types and dense element type interfaces.

## Integration Points

Builtin attribute factories and storage uniquer code use these storage classes to create canonical `DenseElementsAttr`, `DenseStringElementsAttr`, `StringAttr`, and `DistinctAttr` instances. `StringAttrStorage::referencedDialect` connects string attribute names to dialect lookup. Dense storage canonicalization affects equality, memory footprint, hashing, and printer/parser behavior for splats.

## Risks

Dense raw data size assumptions are asserted but not otherwise recovered from; malformed callers can hit assertions. Splat canonicalization means storage size can be smaller than logical element count, so consumers must use attribute APIs rather than assuming one raw element per tensor element. `StringRef` data must be copied correctly into allocator-owned memory to avoid dangling references. Distinct attributes intentionally defeat uniquing, so excessive allocation can grow memory until the allocator is destroyed.

## Test/build signals

Build signals include builtin attribute storage compilation. Behavioral tests should cover dense typed/string splat canonicalization, empty dense data, raw data alignment, string data lifetime, `StringAttr` dialect initialization, and distinct attributes comparing by unique identity even when referencing the same attribute.
