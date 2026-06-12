# Research: sources/llvm-project/mlir/lib/Remark/CMakeLists.txt

## Purpose
Defines the `MLIRRemark` library target that provides MLIR optimization remark streaming support.

## Important APIs/data structures
Builds `RemarkStreamer.cpp` with public links to `MLIRIR` and `LLVMRemarks`.

## Control Flow
CMake creates the library and validates its link libraries with `mlir_check_all_link_libraries`.

## Dependencies
Depends on MLIR IR remark abstractions and LLVM remark serialization infrastructure.

## Integration Points
Used by MLIR contexts/tools that enable optimization remarks and write them in LLVM remark formats.

## Risks
Incorrect linkage would surface as missing LLVM remarks serializer or MLIR context/remark symbols.

## Test/build signals
Successful target build and tests that enable remark output to a file.
