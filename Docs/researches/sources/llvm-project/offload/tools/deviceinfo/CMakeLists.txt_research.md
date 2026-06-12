# Research: sources/llvm-project/offload/tools/deviceinfo/CMakeLists.txt

## Purpose
CMake build rule for the `llvm-offload-device-info` utility.

## Important APIs/data structures
Calls `add_offload_tool`, `llvm_update_compile_flags`, and links the target against `LLVMOffload`.

## Control flow
Declares the executable from `llvm-offload-device-info.cpp`, applies LLVM compile flags, and attaches the liboffload implementation library.

## Dependencies
Depends on public `OffloadAPI.h`, `LLVMOffload`, C++ standard library streams/vectors, and runtime-visible offload devices.

## Integration points
Integrated into the offload tools build and lit substitutions for device information reporting.

## Risks
The tool depends on generated/public Offload API headers and `LLVMOffload`; missing link dependencies show up as unresolved `ol*` symbols.

## Test/build signals
A successful build produces `llvm-offload-device-info`; lit smoke test invokes it through `%offload-device-info`.

## Source notes
This report covers only `sources/llvm-project/offload/tools/deviceinfo/CMakeLists.txt` (9 source lines) from work item `group_006395`.
