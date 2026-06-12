# Research: sources/llvm-project/mlir/test/lib/Dialect/TestIRDLToCpp/TestIRDLToCppDialect.h

## Purpose
This header exposes the generated IRDL-to-C++ test dialect declarations and the conversion pass registration hook.

## Important APIs/Data Structures
It includes `test_irdl_to_cpp.irdl.mlir.cpp.inc`, which provides generated dialect and op classes. It declares `test::registerConvertTestDialectPass()`.

## Control Flow
There is no runtime control flow in the header; it is a compile-time aggregation point for generated declarations.

## Dependencies
The header depends on successful IRDL-to-C++ generation before compilation.

## Integration Points
`TestIRDLToCppDialect.cpp` includes this header before using generated operation classes. Test tool registration code can include it to access the generated dialect and pass hook.

## Risks
The declared `registerConvertTestDialectPass` name is a public hook expectation; if implementation names diverge, callers may fail to link. Generated include availability is controlled by the CMake target.

## Test and Build Signals
The main signal is C++ compilation against the generated include. Link tests or tools that reference the pass registration expose declaration/definition mismatches.
