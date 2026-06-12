# Research: sources/llvm-project/mlir/unittests/Parser/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRParserTests` unit-test executable and links parser tests against parser, IR, LLVM dialect, func dialect, and test dialect libraries.

## Important APIs and Data Structures
`add_mlir_unittest`, `target_include_directories`, and `target_link_libraries` configure the parser test target.

## Control Flow
CMake creates `MLIRParserTests` from `ParserTest.cpp` and `ResourceTest.cpp`, adds the generated test include directory, links core parser/IR and dialect dependencies, and attaches the MLIR test dialect.

## Dependencies
Depends on `MLIRFuncDialect`, `MLIRLLVMDialect`, `MLIRIR`, `MLIRParser`, generated test interface includes, and `MLIRTestDialect`.

## Integration Points
This is the build entry point that brings parser unit tests into the MLIR unittest suite.

## Risks
Parser tests often instantiate dialects indirectly; missing link dependencies can appear only at link time or during dialect loading.

## Test and Build Signals
Successful build and execution of `MLIRParserTests` with parser and resource tests passing are the relevant signals.
