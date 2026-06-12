# Research: sources/llvm-project/offload/tools/deviceinfo/llvm-offload-device-info.cpp

## Purpose
Command-line utility that initializes liboffload, enumerates devices, and prints platform/device properties in a human-readable form.

## Important APIs/data structures
Uses `OffloadAPI.h` entry points: `olInit`, `olIterateDevices`, `olGetPlatformInfo(Size)`, `olGetDeviceInfo(Size)`, and `olShutDown`. Helper templates `printPlatformValue`, `printDeviceValue`, and `doWrite` format typed properties.

## Control flow
`main` calls `printRoot`; `printRoot` initializes liboffload, collects device handles, prints version/count, calls `printDevice` for each handle, and shuts down. `printDevice` fetches the device platform, product name, and a fixed list of properties.

## Dependencies
Depends on public `OffloadAPI.h`, `LLVMOffload`, C++ standard library streams/vectors, and runtime-visible offload devices.

## Integration points
Integrated into the offload tools build and lit substitutions for device information reporting.

## Risks
Pointer-valued properties require a size query and buffer lifetime long enough for printing. The current `printPlatformValue` pointer path passes `sizeof(Val)` instead of the queried size, which is a likely bug for strings. Output is also an implicit test contract.

## Test/build signals
Built by the deviceinfo CMake file and smoke-tested by `test/tools/llvm-omp-device-info.c`, which checks nonzero device count and bracketed device sections.

## Source notes
This report covers only `sources/llvm-project/offload/tools/deviceinfo/llvm-offload-device-info.cpp` (292 source lines) from work item `group_006395`.
