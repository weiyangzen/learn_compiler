# Research: sources/llvm-project/mlir/lib/ABI/CMakeLists.txt

## Purpose
Defines the `MLIRABI` library target for MLIR ABI support code.

## Important APIs/data structures
The CMake target includes `ABITypeMapper.cpp` and `Targets/Test/TestTarget.cpp`. It declares additional headers under `${MLIR_MAIN_INCLUDE_DIR}/mlir/ABI`, LLVM link components `ABI` and `Support`, and public MLIR libraries `MLIRIR` and `MLIRDataLayoutInterfaces`.

## Control Flow
CMake configures a single `add_mlir_library` invocation. Source files are compiled together into the `MLIRABI` library and linked against the listed LLVM/MLIR dependencies.

## Dependencies
Build dependencies are LLVM ABI/Support and MLIR IR/data layout interfaces. Header discovery depends on the ABI include directory.

## Integration Points
Other MLIR components can link `MLIRABI` to access ABI type mapping and the test ABI target. The public link libraries expose IR and data layout interface dependencies transitively.

## Risks
Adding ABI source files without updating this target will omit them from builds. Public/private linkage choices affect downstream consumers. The test target is included in the production library target, so it must remain dependency-light and clearly non-real.

## Test/build signals
Successful `MLIRABI` target compilation validates source inclusion and link dependencies. Build failures here likely indicate missing ABI headers, LLVM ABI component linkage, or data layout interface dependencies.
