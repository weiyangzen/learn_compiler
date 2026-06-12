# Research: sources/llvm-project/offload/CMakeLists.txt

## Purpose
This is the top-level CMake entry point for LLVM's offload runtime subtree. It validates host/platform prerequisites, configures output and install directories, selects offload plugins, wires generated target metadata, enables OMPT and GPU libc options, and adds the runtime, plugin, tool, documentation, and test subdirectories.

## Important APIs and Data Structures
Key cache variables include `OFFLOAD_INCLUDE_TESTS`, `LIBOMPTARGET_PLUGINS_TO_BUILD`, `LIBOMPTARGET_DLOPEN_PLUGINS`, `LIBOMPTARGET_ENABLE_DEBUG`, `LIBOMPTARGET_OMPT_SUPPORT`, `LIBOMPTARGET_GPU_LIBC_SUPPORT`, and `LIBOMPTARGET_USE_LTO`. `LIBOMPTARGET_ALL_TARGETS`, `LIBOMPTARGET_SYSTEM_TARGETS`, and `LIBOMPTARGET_TESTED_PLUGINS` describe supported/tested target triples. `LIBOMPTARGET_ENUM_PLUGIN_TARGETS` is generated and used to configure `include/Shared/Targets.def`.

## Control Flow
CMake first rejects unsupported build environments such as Apple, Windows, WASM, GPU compiler targets, missing C++17, and 32-bit hosts. It then chooses install/output directories, sets test compiler defaults, imports dependency/testing modules, computes plugin lists, configures generated headers, sets compile/link flags, decides OMPT and GPU libc support, adds subdirectories, and creates `offload`, `install-offload`, and `install-offload-stripped` aggregate targets.

## Dependencies
The file depends on LLVM CMake variables, LLVM include and library directories, the `LibomptargetGetDependencies` and `OpenMPTesting` modules, Clang/Flang targets when present, and LLVM runtime CMake infrastructure. It assumes `LIBOMPTARGET_LLVM_INCLUDE_DIRS` has been populated and uses `offload-tblgen`, `plugins-nextgen`, `libomptarget`, and `liboffload` subtrees.

## Integration Points
This file is the integration point between the LLVM monorepo runtime build and the offload runtime. It controls plugin availability for AMDGPU, CUDA, Level Zero, and host, exposes high-level build/install targets to CI, and propagates runtime options into generated headers and compile definitions consumed by C++ sources.

## Risks
Plugin filtering is host-platform sensitive, so misdetected `CMAKE_SYSTEM_PROCESSOR` or `CMAKE_SYSTEM_NAME` can silently drop plugin support. OMPT defaults depend on host OpenMP variables and Windows exclusion. LTO comments document known linker/toolchain fragility. Changes to generated target definitions can break runtime/plugin enum synchronization.

## Test and Build Signals
Build signals include successful configure without the fatal `LIBOMPTARGET_LLVM_INCLUDE_DIRS` check, successful construction of `offload`, and install target availability. When `OFFLOAD_INCLUDE_TESTS` is enabled, `test` and `unittests` are added, making `check-offload` and related lit suites the primary validation path.
