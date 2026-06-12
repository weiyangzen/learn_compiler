# Research: sources/llvm-project/offload/tools/kernelreplay/CMakeLists.txt

## Purpose
CMake build rule for the `llvm-omp-kernel-replay` utility.

## Important APIs/data structures
Calls `add_offload_tool`, `llvm_update_compile_flags`, adds `${LIBOMPTARGET_INCLUDE_DIR}`, and links `LLVMSupport`, `omp`, and `omptarget`.

## Control flow
Creates the executable from `llvm-omp-kernel-replay.cpp`, exposes libomptarget headers, and links against runtime libraries needed for replay entry points.

## Dependencies
Depends on LLVM Support, libomptarget headers/runtime, OpenMP runtime libraries, and recorder-generated JSON/image/global/input/output files.

## Integration points
Integrated into the offload tools build and libomptarget record/replay workflow.

## Risks
The tool directly calls private libomptarget replay APIs, so include/library drift can break compilation or linkage.

## Test/build signals
Record/replay lit tests require this target behind `%omp-kernel-replay`.

## Source notes
This report covers only `sources/llvm-project/offload/tools/kernelreplay/CMakeLists.txt` (14 source lines) from work item `group_006395`.
