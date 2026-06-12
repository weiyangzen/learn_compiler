# Research: sources/llvm-project/offload/plugins-nextgen/amdgpu/CMakeLists.txt

## Purpose
This CMake file configures the next-generation AMDGPU libomptarget plugin. It creates the `omptarget.rtl.amdgpu` target, chooses whether to link directly against ROCm HSA or build with a dynamic HSA shim, and controls whether AMDGPU offload tests are enabled.

## Important APIs and Data Structures
Important CMake commands and variables:

- `find_package(hsa-runtime64 QUIET 1.2.0 HINTS ${CMAKE_INSTALL_PREFIX} PATHS /opt/rocm)`: probes for an HSA runtime package.
- `add_target_library(omptarget.rtl.amdgpu AMDGPU)`: uses the parent helper to create the plugin target with common settings.
- `target_sources(omptarget.rtl.amdgpu PRIVATE src/rtl.cpp)`: adds the main AMDGPU plugin implementation.
- `target_include_directories(... PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/utils)`: adds plugin utility headers.
- `LIBOMPTARGET_DLOPEN_PLUGINS`: controls whether this plugin should avoid direct HSA linkage.
- `LIBOMPTARGET_FORCE_AMDGPU_TESTS`: user option to force AMDGPU tests.
- `LIBOMPTARGET_FOUND_AMDGPU_GPU`: detection result used to enable tests automatically.
- `LIBOMPTARGET_SYSTEM_TARGETS` and `LIBOMPTARGET_TESTED_PLUGINS`: parent-scope reporting variables.

## Control Flow
Configuration first probes for `hsa-runtime64`. It then creates the AMDGPU target and adds `src/rtl.cpp` plus the `utils` include directory.

If HSA was found and `amdgpu` is not listed in `LIBOMPTARGET_DLOPEN_PLUGINS`, the target links directly to `hsa-runtime64::hsa-runtime64`. Otherwise, the build switches to dynamic HSA mode: it adds the `dynamic_hsa` include directory and compiles `dynamic_hsa/hsa.cpp`, which resolves HSA symbols at runtime.

The testing block defines `LIBOMPTARGET_FORCE_AMDGPU_TESTS`. If a supported AMD GPU was detected or tests are forced, the file appends the AMDGCN target triple `amdgcn-amd-amdhsa` to `LIBOMPTARGET_SYSTEM_TARGETS`, records `omptarget.rtl.amdgpu` in `LIBOMPTARGET_TESTED_PLUGINS`, and exports those values to the parent scope. Otherwise, it emits a status message explaining that AMDGPU tests are not generated.

## Dependencies
This file depends on:

- The parent `plugins-nextgen/CMakeLists.txt` for `add_target_library()`.
- ROCm's `hsa-runtime64` CMake package when direct HSA linkage is selected.
- `src/rtl.cpp`, the AMDGPU plugin implementation.
- The `utils` include directory.
- The `dynamic_hsa` shim headers and `hsa.cpp` when direct HSA linkage is not used.

It also depends on device-detection variables and plugin-selection variables from the wider libomptarget build.

## Integration Points
The direct-link path integrates with ROCm through the imported `hsa-runtime64::hsa-runtime64` target.

The dynamic path integrates with the local shim in `dynamic_hsa`, allowing the plugin to build without a direct HSA link and resolve `libhsa-runtime64.so` at runtime.

The test reporting variables integrate with the parent offload test configuration by advertising the AMDGCN system target and the plugin library to test.

## Risks
A system may have HSA headers or libraries installed in unexpected locations. This file only hints `${CMAKE_INSTALL_PREFIX}` and `/opt/rocm`, so nonstandard ROCm installs may fall back to dynamic HSA mode.

If `LIBOMPTARGET_DLOPEN_PLUGINS` contains `amdgpu`, the dynamic shim must expose every HSA symbol used by `src/rtl.cpp`; missing symbols will become runtime initialization failures rather than link-time failures.

The test gate depends on GPU detection or manual forcing. Build bots without supported GPUs will skip AMDGPU tests unless `LIBOMPTARGET_FORCE_AMDGPU_TESTS` is enabled.

## Test and Build Signals
Configuration emits either `Building AMDGPU plugin linked against libhsa` or `Building AMDGPU plugin for dlopened libhsa`, which is the primary signal for the selected dependency mode.

A direct-link build should link against `hsa-runtime64::hsa-runtime64`. A dynamic build should compile `dynamic_hsa/hsa.cpp` and include `dynamic_hsa`.

Test configuration should append `amdgcn-amd-amdhsa` and `omptarget.rtl.amdgpu` when a supported GPU is found or forced; otherwise it should print the no-supported-devices status message.
