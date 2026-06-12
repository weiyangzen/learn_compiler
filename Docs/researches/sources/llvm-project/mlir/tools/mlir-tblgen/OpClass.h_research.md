# Research: sources/llvm-project/mlir/tools/mlir-tblgen/OpClass.h

## Purpose
`OpClass.h` declares the `OpClass` helper used to model generated MLIR operation C++ classes before they are printed by TableGen code generation.

## Important APIs/Data Structures
`OpClass` derives from `mlir::tblgen::Class`. Public APIs include the constructor, `addTrait(Twine trait)`, and `finalize() override`. Private state stores `extraClassDeclaration`, `extraClassDefinition`, and the `ParentClass &parent` representing `::mlir::Op`.

## Control Flow
The header defines `addTrait` inline by appending a trait template parameter to the parent class. Construction and finalization behavior are implemented in `OpClass.cpp`.

## Dependencies
The header includes `mlir/TableGen/Class.h`, which provides `Class`, `ParentClass`, declarations, visibility controls, and generated-class emission utilities.

## Integration Points
Op generation code uses this class to assemble standard op class structure, add traits, and append handwritten `extraClassDeclaration`/`extraClassDefinition` snippets from ODS records.

## Risks
This helper is small but central to op class shape. Any change to trait insertion or finalization affects generated operation classes across dialects. Since `addTrait` converts `Twine` to `std::string`, callers should pass stable string content rather than relying on deferred `Twine` lifetime.

## Test/Build Signals
Compilation validates the declaration. Op generation FileCheck tests provide behavioral coverage for trait emission, inherited constructors/print methods, adaptor aliases, and extra declaration placement.
