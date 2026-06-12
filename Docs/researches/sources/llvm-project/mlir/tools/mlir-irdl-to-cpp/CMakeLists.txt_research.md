# Research: sources/llvm-project/mlir/tools/mlir-irdl-to-cpp/CMakeLists.txt

## Purpose
This CMake file builds the `mlir-irdl-to-cpp` utility, which translates IRDL dialect descriptions into C++ code.

## Important APIs/data structures
- `add_llvm_executable(mlir-irdl-to-cpp ...)` creates the executable target.
- `mlir_target_link_libraries` links `MLIRTargetIRDLToCpp`.
- `setup_host_tool` exposes the executable as a host tool for cross-build/tablegen-like workflows.

## Control flow
CMake declares the executable from `mlir-irdl-to-cpp.cpp`, links the required target library, then registers the host-tool variables `MLIR_IRDL_TO_CPP`, `MLIR_IRDL_TO_CPP_EXE`, and `MLIR_IRDL_TO_CPP_TARGET`.

## Dependencies
It depends on LLVM CMake helper macros and the `MLIRTargetIRDLToCpp` library.

## Integration points
The host-tool setup lets build steps invoke a native `mlir-irdl-to-cpp` even when the target build differs from the host. The target is also part of the normal MLIR tool build.

## Risks
Missing host-tool setup would make generated-code workflows fragile under cross compilation. Missing link libraries surface as unresolved symbols for IRDL-to-C++ translation.

## Test/build signals
Successful configuration creates the `mlir-irdl-to-cpp` target and host-tool variables. Successful build links against `MLIRTargetIRDLToCpp`.
