# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/AttrKindDetail.h

## Purpose
Centralizes mappings between LLVM IR attribute kinds and their MLIR LLVM dialect attribute names.

## Important APIs/data structures
`getAttrKindToNameMapping` returns ordered kind/name pairs, and `getAttrNameToKindMapping` builds a dense reverse map.

## Control Flow
The forward mapping is a static vector of LLVM `Attribute::AttrKind` entries paired with `LLVMDialect::get*AttrName()` helpers. The reverse map is lazily initialized from that list.

## Dependencies
Depends on MLIR LLVM dialect attribute-name helpers and LLVM IR `Attributes.h`.

## Integration Points
Used by LLVM import/export code to keep attribute name conversion consistent across directions.

## Risks
The table must be kept in sync with LLVM dialect support and LLVM upstream attribute changes. Missing entries can cause dropped attributes or fallback behavior elsewhere.

## Test/build signals
Tests should import/export LLVM IR functions with each supported attribute kind and check stable MLIR spelling. Build catches removed LLVM enum names or renamed dialect helpers.
