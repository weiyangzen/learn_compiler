# Research: sources/llvm-project/mlir/test/lib/IR/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRTestIR` library, aggregating IR-focused MLIR test passes for bytecode, diagnostics, dominance, function interfaces, visitors, symbol uses, regions, types, printing, and other core IR behaviors.

## Important APIs/Data Structures
- `add_mlir_library(MLIRTestIR ...)` declares the test-only target and source list.
- `EXCLUDE_FROM_LIBMLIR` keeps these passes out of production `libMLIR`.
- `LINK_LIBS PUBLIC MLIRTestDialect` and `mlir_target_link_libraries` define dependencies.
- `target_include_directories` exposes generated and source test dialect headers to these passes.

## Control Flow
CMake collects all listed IR test `.cpp` files into one target, links bytecode/function/pass support libraries, and adds include paths for the test dialect definitions used by several files.

## Dependencies
The target depends on `MLIRTestDialect`, `MLIRPass`, `MLIRBytecodeReader`, `MLIRBytecodeWriter`, and `MLIRFunctionInterfaces`, plus local test dialect include directories.

## Integration Points
The library is linked into MLIR testing binaries so each file's registration function can expose its `test-*` passes to lit tests.

## Risks
Adding a new IR test source without matching link libraries or include directories can break the aggregate target. Because many files rely on generated test dialect headers, build ordering and binary include paths are important.

## Test/Build Signals
Primary signals are successful target generation, compilation of every listed IR test file, and lit tests finding the registered passes without missing dialect or bytecode symbols.
