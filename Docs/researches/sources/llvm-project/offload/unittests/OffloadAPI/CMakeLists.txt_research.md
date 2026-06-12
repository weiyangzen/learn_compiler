# Research: sources/llvm-project/offload/unittests/OffloadAPI/CMakeLists.txt

## Purpose
Defines the OffloadAPI gtest unit-test suites and their source membership for device, event, init, kernel, memory, platform, program, queue, and symbol coverage.

## Important APIs/Data Structures
- Uses `set` to define `PLUGINS_TEST_COMMON` as `LLVMOffload` and `PLUGINS_TEST_INCLUDE` with libomptarget and local common include paths.
- Uses `add_subdirectory(device_code)` to build device binaries needed by kernel and memory tests.
- Uses `add_offload_unittest` 9 times to group gtest sources by API area.

## Control Flow
- CMake first configures common library/include variables, then descends into `device_code`, then declares each host-side unittest target.
- The `init.unittests` target gets `DISABLE_WRAPPER` so initialization tests can call `olInit`/`olShutDown` directly.
- All other suites inherit the common environment wrapper from shared test support.

## Dependencies
- Depends on `LLVMOffload`, `LIBOMPTARGET_INCLUDE_DIR`, `common`, and the helper macro `add_offload_unittest`.
- The listed test sources depend on `common/Fixtures.hpp` and `common/Environment.hpp` for device discovery, queue/program setup, and assertion wrappers.

## Integration Points
- This is the host-side integration point tying API-specific test files to CTest/gunit targets.
- The listed work item includes `platform/olRegisterRPCCallback.cpp`, but this CMake file registers only `olGetPlatformInfo.cpp` and `olGetPlatformInfoSize.cpp` in the platform suite, so that callback test is not integrated here.

## Risks
- Source files that exist outside an `add_offload_unittest` block are easy to miss in regular builds.
- The `DISABLE_WRAPPER` compile definition is suite-specific; applying or omitting it incorrectly changes initialization lifetime behavior.

## Test/Build Signals
- Build signal: all named `*.unittests` targets configure and link against LLVMOffload.
- Runtime signal: CTest/gtest can enumerate suites such as `device.unittests`, `kernel.unittests`, and `queue.unittests`.
