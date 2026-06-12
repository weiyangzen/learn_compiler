# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/IR/TypeDetail.h

## Purpose
This header contains private storage implementations for LLVM dialect types. Its main responsibility is uniquing and mutation support for LLVM struct types, plus common element-type-and-size storage for LLVM array and vector-like types.

## Important APIs/data structures
`LLVMStructTypeStorage` is a `TypeStorage` subclass with a nested transient `Key` type. The key distinguishes identified structs by name and literal structs by element list and packedness. Identified structs also have mutable body storage with packed, opaque, and initialized flags. `LLVMTypeAndSizeStorage` stores a `Type` element and unsigned element count for array, fixed-vector, and scalable-vector style types. `AttrTypeSubElementHandler<LLVMStructTypeStorage::Key>` supports walking and replacement of literal struct subelements.

## Control Flow
Struct storage construction splits literal and identified cases. Literal structs copy the type list into allocator-owned key storage and encode packedness in key flags. Identified structs copy the name into key storage, set the identified flag, and optionally mark the mutable state initialized and opaque. `mutate` only succeeds for identified structs, fails for intentionally opaque structs, and after initialization only accepts an identical body and packedness. `getAsKey` reconstructs a comparable key for uniquing.

## Dependencies
The header depends on `LLVMTypes.h`, MLIR type storage support, `TypeStorageAllocator`, `LogicalResult`, and LLVM bitfield helpers. It relies on MLIR's type uniquing infrastructure calling `hashKey`, `operator==`, and `construct`.

## Integration Points
Public LLVM dialect type classes use these storage records behind the scenes. The subelement handler integrates the storage key with MLIR's attribute/type replacement machinery, especially for literal structs. Identified structs deliberately reject subelement replacement because their mutable body semantics are not handled by this generic replacement hook.

## Risks
The storage relies on compact bitfields and raw pointers into allocator-owned memory; incorrect key copying or size flag handling would corrupt uniquing. Identified structs are mutable until initialized, so callers must respect the one-time initialization model. `isOpaque` is meaningful only for identified structs, and several accessors assert on the wrong struct kind. Replacement support is incomplete for identified structs by design.

## Test/build signals
Build coverage comes from LLVM dialect type compilation. Important tests should create literal, packed literal, identified, initialized, and opaque identified structs; check uniquing behavior; verify repeated compatible and incompatible body mutation; and exercise type replacement through literal struct element lists.
