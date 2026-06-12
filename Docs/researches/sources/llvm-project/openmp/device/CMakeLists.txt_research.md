# Research: sources/llvm-project/openmp/device/CMakeLists.txt

## Purpose
This CMake file builds the OpenMP device runtime bitcode/static archive for GPU targets. It combines device runtime sources through LTO into `libomptarget-<target>.bc` and packages that bitcode into `ompdevice`.

## Important APIs/Data Structures
Important variables are `src_files`, `compile_options`, `target_name`, `libompdevice`, and `ompdevice`. Target-specific branches choose `amdgpu`, `nvptx`, or `spirv` and add corresponding compile/link options.

## Control Flow
The file warns if the compiler is not the exact LLVM Clang version, enumerates device runtime sources, assembles freestanding GPU compile options, selects target-specific flags, creates `libompdevice` as an executable used to trigger LTO bitcode emission, installs it, imports the generated bitcode as `ompdevice.all_objs`, creates a static `ompdevice` archive around it, and registers it with the OpenMP meta-target.

## Dependencies
It depends on LLVM version variables, target triple/compiler target variables, Clang GPU options, the OpenMP device headers, libc/offload include directories, and `openmp_register_meta_dep`.

## Integration Points
Included from top-level OpenMP CMake when the default target/compiler target is GPU-like. The produced bitcode is installed under `OPENMP_INSTALL_LIBDIR` and consumed by offloading toolchains.

## Risks
Target selection is based on regexes over triples. Unknown GPU triples can leave `target_name` unset. LTO/linker options differ for SPIR-V versus AMDGPU/NVPTX and are sensitive to compiler support.

## Test/Build Signals
Successful builds emit `libomptarget-amdgpu.bc`, `libomptarget-nvptx.bc`, or `libomptarget-spirv.bc` plus the `ompdevice` archive. Build failures usually indicate compiler version/target option incompatibility.
