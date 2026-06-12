# Research: sources/llvm-project/mlir/tools/mlir-src-sharder/CMakeLists.txt

## Purpose
This CMake file builds `mlir-src-sharder`, a tablegen-style helper that prefixes generated source shards with shard-selection macros.

## Important APIs/data structures
- `LLVM_LINK_COMPONENTS` is set to `Support`.
- `LIBS` contains `MLIRSupport`.
- `add_tablegen(mlir-src-sharder MLIR_SRC_SHARDER ...)` declares the tool.
- `set_target_properties(... FOLDER "MLIR/Tablegenning")` categorizes the target in IDEs.

## Control flow
CMake creates the tablegen helper, sets its folder property, links support libraries, and checks link libraries.

## Dependencies
It depends on LLVM support, MLIR support, and tablegen-style CMake helper macros.

## Integration points
The generated `MLIR_SRC_SHARDER` tool variable can be used by build rules that shard generated operation definitions.

## Risks
Missing support linkage breaks file utility usage in the tool. Removing the tablegen wrapper would make the tool less accessible to generation rules.

## Test/build signals
Successful build produces `mlir-src-sharder` and exports it as `MLIR_SRC_SHARDER`.
