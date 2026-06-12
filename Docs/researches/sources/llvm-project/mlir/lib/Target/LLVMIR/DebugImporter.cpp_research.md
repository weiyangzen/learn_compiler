# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/DebugImporter.cpp

## Purpose
Imports LLVM debug metadata and debug locations into MLIR LLVM dialect debug attributes and locations.

## Important APIs/data structures
`DebugImporter`, `translateLoc`, `translateFuncLocation`, `translateExpression`, `translateGlobalVariableExpression`, `translate(llvm::DINode *)`, and many `translateImpl` overloads for LLVM DI node classes.

## Control Flow
The importer caches DINode translations, uses cycle-aware replacement for recursive compile units/subprograms/composite types, converts concrete LLVM metadata classes through explicit dispatch, wraps function subprograms in fused locations, and maps `DILocation` scopes/inlined-at chains to MLIR location constructs.

## Dependencies
Depends on LLVM debug metadata classes, DWARF constants, MLIR LLVM debug attribute definitions, MLIR location classes, and `CyclicReplacerCache`.

## Integration Points
Used by LLVMIR import to preserve function, instruction, variable, type, and expression debug information in MLIR form.

## Risks
Unsupported or malformed metadata returns null attributes and may cause enclosing lists to be dropped. `dropDICompositeTypeElements` trades fidelity for protection against expensive recursive traversal. Cycle handling must remain consistent with MLIR recursive DI attribute interfaces.

## Test/build signals
Tests should import recursive types, compile units, subprograms, call-site locations, variable expressions, annotations, invalid subranges, and the composite-element-dropping option.
