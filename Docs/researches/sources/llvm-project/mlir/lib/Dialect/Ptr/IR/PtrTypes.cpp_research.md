# Research: sources/llvm-project/mlir/lib/Dialect/Ptr/IR/PtrTypes.cpp

## Purpose
This file implements Ptr dialect type behavior for pointer data-layout queries, layout compatibility, layout entry verification, and pointer metadata type validation.

## Important APIs/data structures
Important APIs include `getPointerSpec`, `PtrType::areCompatible`, `getABIAlignment`, `getIndexBitwidth`, `getTypeSizeInBits`, `getPreferredAlignment`, `verifyEntries`, and `PtrMetadataType::verify`. Key data structures are `PtrType`, `PtrMetadataType`, `SpecAttr`, `MemorySpaceAttrInterface`, `DataLayoutEntryInterface`, `DataLayoutSpecInterface`, and `DataLayoutIdentifiedEntryMap`.

## Control Flow
Pointer spec lookup scans type data-layout entries for a matching memory space. If no exact spec is found for the default memory space, it synthesizes a 64-bit pointer spec with 8-bit alignment defaults. Compatibility checks each new pointer layout entry against the old layout or default memory-space fallback, requiring equal pointer size and compatible ABI alignment divisibility. Query methods return the matched spec fields in bytes or bits, falling back to default memory-space pointer layout for non-default spaces. Entry verification requires pointer layout attributes to be `#ptr.spec`. Pointer metadata verification rejects ptr-like types without metadata.

## Dependencies
The implementation depends on Ptr type and attribute declarations, MLIR data-layout interfaces, memory-space attributes, and builtin type support.

## Integration Points
These methods are used by MLIR data layout to answer pointer size, ABI alignment, preferred alignment, and index-bitwidth queries. Ptr operations such as `TypeOffsetOp` and memory verification rely on accurate data-layout behavior. `PtrMetadataType` integrates with ptr-like type interfaces used by cast/metadata operations.

## Risks
The default pointer spec assumes 64-bit pointers and 1-byte alignment when default memory-space information is absent or requested, which may be too weak for targets that require explicit layouts. Compatibility only checks size and ABI alignment relation, not preferred alignment or index width. Layout entries are cast to `PtrType` after checking type entries, so malformed type entries outside expected Ptr layout usage could assert.

## Test/build signals
Tests should cover explicit and default memory-space specs, non-default fallback behavior, incompatible size/alignment layout changes, index width defaulting, invalid non-`#ptr.spec` entries, and metadata type rejection for ptr-like values without metadata. Build signals include successful linkage with data-layout interfaces.
