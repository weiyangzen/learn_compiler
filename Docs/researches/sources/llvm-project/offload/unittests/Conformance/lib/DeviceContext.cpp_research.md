# Research: sources/llvm-project/offload/unittests/Conformance/lib/DeviceContext.cpp

## Purpose
Implementation of conformance device discovery, platform selection, binary loading, symbol lookup, managed allocation, and kernel launch.

## Important APIs/data structures
Uses liboffload APIs `olInit`, `olShutDown`, `olIterateDevices`, `olGetDeviceInfo`, `olGetPlatformInfo`, `olMemAlloc`, `olCreateProgram`, `olGetSymbol`, and `olLaunchKernel`.

## Control flow
A static wrapper initializes liboffload once. Device discovery caches non-host devices with names/platforms/backends. Context constructors select devices. `loadBinary` chooses backend-specific file extension, reads the binary, creates a program, and later launches symbols with 1D launch sizes.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
Static initialization/shutdown order matters. Binary extension inference excludes unsupported backends, and fatal errors are used for invalid device selection.

## Test/build signals
All conformance runs depend on this file; unsupported platform warnings, binary read errors, symbol lookup failures, or launch failures originate here.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/lib/DeviceContext.cpp` (308 source lines) from work item `group_006395`.
