# Research: sources/llvm-project/offload/plugins-nextgen/level_zero/CMakeLists.txt

## Purpose
This CMake file builds the next-generation Level Zero plugin, selecting either direct linkage against `ze_loader` or a local dynamic wrapper. It also controls whether Level Zero tests and the `spirv64-intel` system target are enabled.

## Important APIs/Data Structures
Key CMake variables are `LIBOMPTARGET_DEP_LEVEL_ZERO_INCLUDE_DIR`, `LIBOMPTARGET_DEP_LEVEL_ZERO_LIBRARY`, `LIBOMPTARGET_DLOPEN_PLUGINS`, `LIBOMPTARGET_FOUND_INTELGPU_GPU`, `LIBOMPTARGET_FORCE_LEVELZERO_TESTS`, `LIBOMPTARGET_SYSTEM_TARGETS`, and `LIBOMPTARGET_TESTED_PLUGINS`. `LEVEL_ZERO_SRC_FILES` lists the core source files used by the target.

## Control Flow
The script searches for `level_zero/ze_api.h` and then `ze_loader`. It creates `omptarget.rtl.level_zero`, adds core sources, and sets include directories. If a Level Zero library is found and the plugin is not configured for dlopen, it links directly to the loader, with separate Unix and Windows handling. Otherwise it includes `dynamic_l0` and adds `dynamic_l0/L0DynWrapper.cpp`. Test-target registration occurs only when Intel GPU hardware is detected or `LIBOMPTARGET_FORCE_LEVELZERO_TESTS` is enabled.

## Dependencies
The build depends on libomptarget CMake helpers, LLVM include variables, Level Zero headers and optionally `ze_loader`, and platform-specific linker behavior. The dynamic path depends on the subset headers under `dynamic_l0`.

## Integration Points
This file wires all Level Zero implementation units into the plugin library and chooses how Level Zero symbols are provided to code including `level_zero/ze_api.h`. It also informs parent-scope target and test lists used by the broader offload build.

## Risks
`src/L0Program.cpp` appears twice in `LEVEL_ZERO_SRC_FILES`, which can produce duplicate source-list noise or build-system surprises. Direct-link and dlopen modes use different include roots, so drift between system Level Zero headers and the local subset can expose inconsistencies. Test registration is hardware-gated unless forced, so CI without Intel GPUs may miss regressions.

## Test/Build Signals
Configure logs should state whether the plugin is linked against Level Zero or built for dlopened Level Zero. A successful build should compile all listed sources and either link `ze_loader` or include `L0DynWrapper.cpp`. Test signals include parent-scope registration of `spirv64-intel` and `omptarget.rtl.level_zero` when hardware detection or force mode is active.
