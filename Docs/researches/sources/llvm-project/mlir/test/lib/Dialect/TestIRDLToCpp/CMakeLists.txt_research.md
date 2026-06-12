# Research: sources/llvm-project/mlir/test/lib/Dialect/TestIRDLToCpp/CMakeLists.txt

## Purpose
This CMake file generates and builds the C++ dialect produced from an IRDL description for tests.

## Important APIs/Data Structures
It invokes `add_irdl_to_cpp_target(TestIRDLToCppGen test_irdl_to_cpp.irdl.mlir)` and builds `MLIRTestIRDLToCppDialect` from `TestIRDLToCppDialect.cpp`.

## Control Flow
CMake first declares the IRDL-to-C++ generation target, then makes the library depend on it so generated `.inc` files are available before compilation.

## Dependencies
The library links `MLIRIR`, `MLIRPass`, `MLIRSCFDialect`, `MLIRTransforms`, and `MLIRTestDialect`.

## Integration Points
The generated dialect library is used by test tools to validate that IRDL-generated C++ APIs participate in dialect conversion and registration.

## Risks
Build ordering depends on `TestIRDLToCppGen`. Missing generated artifacts or include path changes will break compilation before tests run.

## Test and Build Signals
Successful generation of `test_irdl_to_cpp.irdl.mlir.cpp.inc` and library compilation are primary signals. Runtime tests use the conversion pass registered by the C++ file.
