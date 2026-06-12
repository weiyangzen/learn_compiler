# Research: sources/llvm-project/mlir/tools/tblgen-to-irdl/CMakeLists.txt

## Purpose
This CMake file defines the `tblgen-to-irdl` TableGen executable that emits IRDL dialect definitions from ODS/TableGen records.

## Important APIs/Data Structures
It uses `add_tablegen` with project `MLIR`, destination `${MLIR_TOOLS_INSTALL_DIR}`, and export set `MLIR`. The target sources are `tblgen-to-irdl.cpp` and `OpDefinitionsGen.cpp`. It links `MLIRIR`, `MLIRIRDL`, `MLIRTblgenLib`, and `MLIRSupport`.

## Control Flow
CMake sets the LLVM component dependency to `TableGen`, creates the tablegen executable, links the required MLIR libraries, and runs `mlir_check_all_link_libraries`.

## Dependencies
The target requires LLVM TableGen support and MLIR IR, IRDL dialect, TableGen library, and support libraries.

## Integration Points
This build rule packages the IRDL generator backend registered in `OpDefinitionsGen.cpp` with the generic TableGen driver in `tblgen-to-irdl.cpp`.

## Risks
Because `OpDefinitionsGen.cpp` builds actual IRDL operations, missing `MLIRIRDL` or `MLIRIR` linkage causes build failures. Install/export settings must remain aligned with the rest of MLIR tooling.

## Test/Build Signals
Signals include successful creation of the `tblgen-to-irdl` executable, link-library checks passing, and generator execution on dialect TableGen input with `-gen-dialect-irdl-defs`.
