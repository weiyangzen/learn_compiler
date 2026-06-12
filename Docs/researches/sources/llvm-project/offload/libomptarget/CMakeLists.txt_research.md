# Research: sources/llvm-project/offload/libomptarget/CMakeLists.txt

## Purpose
This CMake file defines the `omptarget` shared library, the target-independent OpenMP offload runtime.

## Important APIs/Data Structures
The `omptarget` target includes core runtime files (`device.cpp`, `interface.cpp`, `omptarget.cpp`, `OffloadRTL.cpp`, `LegacyAPI.cpp`, `PluginManager.cpp`, `DeviceImage.cpp`), OpenMP API/mapping/interop/OMPT files, and `KernelLanguage/API.cpp`. It requires an `omp` target, links LLVM components (`FrontendOpenMP`, `Support`, `Object` unless using the LLVM dylib), and links configured `omptarget.rtl.${plugin}` targets.

## Control Flow
Configuration rejects builds without `omp`, creates the shared library, resolves LLVM linkage, sets private include directories, optionally uses the exports version script, defines target/debug macros, links plugins, applies offload compile/link flags, sets RPATHs, and installs the library.

## Dependencies
Dependencies are the OpenMP runtime target, LLVM libraries, libomptarget generated/binary include directories, configured plugin targets, offload compile/link flag variables, and the optional `exports` file.

## Integration Points
This target is the build home for all listed libomptarget runtime source files. It links the same plugin family that `PluginManager.cpp` instantiates and exposes the public ABI implemented by `interface.cpp`, `OpenMP/API.cpp`, `LegacyAPI.cpp`, and `KernelLanguage/API.cpp`.

## Risks
The hard dependency on `omp` means standalone libomptarget builds fail unless OpenMP is enabled in LLVM runtimes. Private plugin linkage and RPATH layout must match install/runtime discovery expectations. Optional version-script behavior can create platform-specific export differences.

## Test/Build Signals
Successful build requires `omp`, LLVM components, and at least the selected plugin targets to link. Runtime validation should include ABI symbol export checks, plugin-backed target execution, and install-tree RPATH behavior.
