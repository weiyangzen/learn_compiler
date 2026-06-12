# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/DataLayoutImporter.cpp

## Purpose
Converts LLVM `DataLayout` strings into MLIR DLTI data layout specification attributes.

## Important APIs/data structures
`getFloatType`, `DataLayoutImporter` parse helpers, `dataLayoutSpecFromDataLayoutStr`, and public `translateDataLayout`.

## Control Flow
The importer appends a default data layout to the source string, tokenizes by `-`, parses recognized prefixes for endianness, address spaces, mangling, stack/function pointer alignment, integer/float/pointer alignment, and legal integer widths, then assembles `DataLayoutSpecAttr` entries.

## Dependencies
Depends on MLIR DLTI dialect, builtin attributes/types, data layout interfaces, LLVM `DataLayout`, and LLVM string parsing helpers.

## Integration Points
Used by LLVMIR import to represent LLVM module layout in MLIR form, preserving enough target layout information for later passes and export.

## Risks
Unhandled tokens are stored internally but not surfaced in the final spec. Duplicate keys keep the first parsed entry, and unsupported float widths or malformed tokens yield an empty spec.

## Test/build signals
Tests should cover common LLVM data layout strings, default fallback behavior, pointer address spaces, function pointer alignment, legal integer widths, invalid tokens, and duplicate entries.
