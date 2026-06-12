# Research: sources/llvm-project/offload/unittests/Conformance/lib/CMakeLists.txt

## Purpose
CMake rule for the `MathTest` static support library used by conformance executables.

## Important APIs/data structures
Builds `CommandLineExtras.cpp`, `DeviceContext.cpp`, `DeviceResources.cpp`, `ErrorHandling.cpp`, and `TestConfig.cpp`; exports the include directory and links LLVM/liboffload support libraries.

## Control flow
Defines the library, adds public headers, applies `-fno-rtti` when LLVM RTTI is off, includes libc common utilities, and links `LLVMOffload`, `LLVMSupport`, `LLVMDemangle`, and `llvm-libc-common-utilities`.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
Header-only templates in `include/mathtest` depend on this library for non-template device/runtime operations. Link dependency omissions show up in every conformance executable.

## Test/build signals
Conformance tests link to `MathTest`; successful build validates public include paths and offload/libc utility linkage.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/lib/CMakeLists.txt` (11 source lines) from work item `group_006395`.
