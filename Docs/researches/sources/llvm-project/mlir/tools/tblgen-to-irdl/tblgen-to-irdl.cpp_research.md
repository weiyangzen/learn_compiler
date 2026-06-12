# Research: sources/llvm-project/mlir/tools/tblgen-to-irdl/tblgen-to-irdl.cpp

## Purpose
This is the top-level executable entry point for the `tblgen-to-irdl` tool. It uses the same MLIR TableGen main driver as `mlir-tblgen` but is linked with IRDL-specific backends.

## Important APIs/Data Structures
The file registers a `print-records` action with `GenRegistration`, taking a `RecordKeeper` and writing all records to the output stream.

## Control Flow
Static initialization registers `print-records`. `main` simply returns `MlirTblgenMain(argc, argv)`, allowing registered backends such as `gen-dialect-irdl-defs` to handle command-line-selected actions.

## Dependencies
The source includes `mlir/TableGen/GenInfo.h`, `mlir/Tools/mlir-tblgen/MlirTblgenMain.h`, and LLVM `RecordKeeper`.

## Integration Points
It is compiled together with `OpDefinitionsGen.cpp` into the `tblgen-to-irdl` target. The shared TableGen main driver provides parsing, include handling, and backend dispatch.

## Risks
Like other TableGen tools, backend availability depends on linked translation units and static initialization. The generic `print-records` action is a debugging path and does not validate IRDL generation.

## Test/Build Signals
Successful execution of `tblgen-to-irdl -print-records` validates the driver path. Successful `-gen-dialect-irdl-defs` runs validate that the IRDL backend is linked and registered.
