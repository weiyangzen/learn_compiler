# Research: sources/llvm-project/mlir/test/lib/Dialect/TestDyn/CMakeLists.txt

## Purpose
This CMake file builds the test-only dynamic dialect support library.

## Important APIs/Data Structures
It uses `add_mlir_dialect_library` to define `MLIRTestDynDialect` from `TestDynDialect.cpp` and `mlir_target_link_libraries` to link `MLIRIR`.

## Control Flow
CMake declares the library, excludes it from the aggregate `libMLIR`, then wires its public MLIR IR dependency.

## Dependencies
The only explicit dependency is `MLIRIR`, which provides `DialectRegistry`, `DynamicDialect`, dynamic op definitions, and operation verification APIs.

## Integration Points
The produced `MLIRTestDynDialect` library is consumed by MLIR test tools that need the `test_dyn` dynamic dialect registered.

## Risks
Because the target is `EXCLUDE_FROM_LIBMLIR`, test executables must link it explicitly. Missing linkage will show up as absent dynamic dialect registration at runtime.

## Test and Build Signals
Build signal is successful compilation of `TestDynDialect.cpp`. Runtime signal is lit tests that parse or verify `test_dyn.one_result` after loading the test dynamic dialect.
