# Research: sources/llvm-project/mlir/tools/mlir-tblgen/DialectInterfacesGen.cpp

## Purpose
`DialectInterfacesGen.cpp` generates C++ declarations for MLIR dialect interface classes from `DialectInterface` TableGen records.

## Important APIs/Data Structures
The generator registers `gen-dialect-interface-decls`. `DialectInterfaceGenerator` owns the filtered interface records and emits declarations. Important helpers include `emitCPPType`, `emitMethodNameAndArgs`, `getAllInterfaceDefinitions`, `emitInterfaceMethodDoc`, `emitInterfaceMethodsDef`, and `emitConstructor`.

## Control Flow
The generator filters out interface definitions not located in the main input file, sorts the remaining records by TableGen ID for source order stability, and emits each interface in its C++ namespace. For each method, it emits documentation, virtual signature, and then either a declaration, pure virtual marker, or inline body. Constructors become protected when any interface method is pure virtual.

## Dependencies
The file depends on `CppGenUtilities.h`, `DocGenUtilities.h`, `mlir/Support/IndentedOstream.h`, MLIR TableGen interface wrappers, `GenInfo`, LLVM codegen helpers, TableGen records/errors/backend, and formatting/string utilities.

## Integration Points
Generated classes derive from `::mlir::DialectInterface::Base<InterfaceName>` and are included by dialect interface headers. Method bodies and extra declarations come from TableGen interface records and become part of the public C++ API.

## Risks
The main-file filter prevents included interface definitions from being emitted unintentionally, but can surprise users expecting transitive interfaces. Type emission assumes non-empty type strings and appends spacing based on pointer/reference suffixes. Inline method body formatting is sensitive to indentation and exact output checks.

## Test/Build Signals
Build coverage is from `mlir-tblgen`. Functional signals are `-gen-dialect-interface-decls` tests covering declarations, pure virtual methods, default bodies, descriptions, extra declarations, namespace emission, constructor visibility, and filtering of included records.
