# Research: sources/llvm-project/offload/unittests/OffloadAPI/device_code/CMakeLists.txt

## Purpose
Builds the small offload device binaries used by the OffloadAPI host-side gtests.

## Important APIs/Data Structures
- Uses `add_offload_test_device_code` to compile device-code snippets into backend-specific binary artifacts.
- Declared binaries include `foo`, `bar`, `noargs`, `multiargs`, `byte`, `localmem`, `localmem_reduction`, `localmem_static`, `single_counter`, `global`, `global_ctor`, `global_dtor`, `sequence`.
- `offload_device_binaries` is a custom aggregate target depending on the generated `.bin` outputs.

## Control Flow
- CMake evaluates a flat list of device-binary build requests.
- The resulting artifacts are later found by `TestEnvironment::loadDeviceBinary` using the configured `DEVICE_CODE_PATH` and backend-specific extensions.

## Dependencies
- Depends on the parent defining `add_offload_test_device_code` and the offload compiler pipeline for AMDGPU, CUDA, or Level Zero/SPIR-V targets.
- Each listed `.cpp` file supplies one kernel or global symbol scenario for host tests.

## Integration Points
- Integrated from the parent OffloadAPI CMake file via `add_subdirectory(device_code)`.
- Exports `OFFLOAD_TEST_DEVICE_CODE_PATH` to the parent scope so host tests can locate the binaries.
- Host tests use binary names such as `foo`, `global`, `localmem`, and `single_counter` when creating programs.

## Risks
- Binary name mismatches break tests at runtime when `loadDeviceBinary` cannot find the expected extension-specific file.
- Backend availability controls which binary extensions can be produced and consumed.

## Test/Build Signals
- Build signal: the device binary targets complete and produce `.amdgpu.bin`, `.nvptx64.bin`, or `.spirv64.bin` files as appropriate.
- Runtime signal: program creation tests can read these files and resolve expected symbols.
