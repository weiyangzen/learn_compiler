# Research: sources/llvm-project/offload/unittests/OffloadAPI/symbol/olGetSymbolInfoSize.cpp

## Purpose
This file tests `olGetSymbolInfoSize`, the query used to discover the output buffer size needed for symbol information properties.

## Important APIs/Data Structures
Fixtures provide `Kernel` and `Global` symbol handles. The API under test is `olGetSymbolInfoSize(symbol, property, &Size)`. Expected sizes are `sizeof(ol_symbol_kind_t)`, `sizeof(void *)`, and `sizeof(size_t)`.

## Control Flow
Kernel and global tests both query the `KIND` property. Global tests additionally query global-variable address and size property sizes. Invalid tests check null handle, invalid property enumeration, and null size pointer.

## Dependencies
The tests depend on the common Offload symbol fixtures, `OffloadAPI.h`, and GoogleTest assertion helpers.

## Integration Points
The size query is the companion to `olGetSymbolInfo`. These tests ensure callers can allocate correctly typed buffers before retrieving values.

## Risks
The file does not test kernel rejection for global-only property-size queries, even though `olGetSymbolInfo` rejects those properties on kernel handles.

## Test/Build Signals
Passing shows that the symbol info-size dispatch table reports ABI-compatible buffer sizes and validates basic bad inputs.
