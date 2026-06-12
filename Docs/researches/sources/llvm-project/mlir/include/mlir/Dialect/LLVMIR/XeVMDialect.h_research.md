# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/XeVMDialect.h

## Purpose
Provides the public C++ include for the XeVM dialect, an LLVM dialect extension for Intel GPU hardware features.

## Important APIs/data structures
- Includes generated enum declarations from `XeVMOpsEnums.h.inc`.
- Includes generated attribute classes via `XeVMOpsAttributes.h.inc`.
- Includes generated operation classes via `XeVMOps.h.inc`.
- Includes generated dialect declarations via `XeVMOpsDialect.h.inc`.

## Control flow
No runtime control flow is declared here. Compile-time macro selection controls which generated TableGen fragments are included.

## Dependencies
Depends on bytecode, LLVM dialect, dialect/op-definition, and LLVM module translation headers. Generated content comes from `XeVMOps.td`.

## Integration points
Clients include this file to build, parse, verify, translate, or register XeVM operations and attributes. The inclusion of `ModuleTranslation.h` signals integration with LLVM IR translation.

## Risks
The generated enum include must precede generated attributes/ops that reference those enum types. Header users depend on all generated files being available in the build tree.

## Test/build signals
Successful compilation of XeVM dialect users validates generated include order. XeVM parser/printer, verifier, and translation tests exercise the declarations surfaced here.
