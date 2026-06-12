# Research: sources/llvm-project/mlir/examples/standalone/standalone-opt/CMakeLists.txt

## Purpose
Builds the standalone optimizer executable.

## Important APIs/Data Structures
Target `standalone-opt`, linked libraries `MLIRArithDialect`, `MLIROptLib`, `MLIRRegisterAllDialects`, `MLIRRegisterAllPasses`, and `MLIRStandalone`.

## Control Flow
The file declares the executable, applies LLVM compile flags, links required MLIR and standalone libraries, and checks link-library consistency.

## Dependencies
Depends on LLVM executable helper functions and the standalone dialect library.

## Integration Points
Integrated as a primary test/developer tool for the standalone dialect and pass.

## Risks
Linking both register-all libraries and selective registry code can increase dependency size, but is acceptable for an example tool.

## Test/Build Signals
Signals are a built `standalone-opt` executable and clean `mlir_check_all_link_libraries` output.
