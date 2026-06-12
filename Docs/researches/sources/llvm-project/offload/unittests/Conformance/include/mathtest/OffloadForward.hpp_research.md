# Research: sources/llvm-project/offload/unittests/Conformance/include/mathtest/OffloadForward.hpp

## Purpose
Forward declarations for opaque liboffload C API types used by conformance headers without including the full API header.

## Important APIs/data structures
Declares `ol_error_struct_t`, `ol_device_impl_t`, `ol_program_impl_t`, and `ol_symbol_impl_t` inside `extern "C"`.

## Control flow
Headers can store/pass offload handles while keeping compile dependencies lighter; implementation files include `OffloadAPI.h` for full definitions and functions.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated into the `MathTest` support library and included by each conformance test executable.

## Risks
Forward declarations must match public API typedef backing structs. Drift causes ABI/type incompatibility at compile time.

## Test/build signals
Build signal is successful compilation of `DeviceContext.hpp`/`DeviceResources.hpp` consumers without full offload includes.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/include/mathtest/OffloadForward.hpp` (39 source lines) from work item `group_006395`.
