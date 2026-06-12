# Research: sources/llvm-project/offload/README.txt

## Purpose
This README gives a short overview of the LLVM OpenMP offloading runtime library, `libomptarget`, and points readers to parent documentation and the OpenMP website for build details.

## Important APIs and Data Structures
The file does not define code APIs. Its important data is the supported architecture matrix: Linux hosts on Intel 64, IBM Power big/little endian, and AArch64 little endian, plus offload targets for x86_64, Power, AArch64, NVIDIA CUDA GPUs, and AMD GPUs.

## Control Flow
There is no runtime control flow. The document flows from build-documentation references to host architecture support and then device architecture support.

## Dependencies
The README depends on external documentation in the parent `README.rst` and the OpenMP LLVM support/FAQ site. It also implicitly depends on the current runtime implementation matching the documented support list.

## Integration Points
The file is user-facing context for the `offload` subtree and helps orient developers before using the CMake cache files, CI scripts, or runtime headers in this same directory.

## Risks
The main risk is staleness: supported host/device architectures can change faster than this short README. The document says the current library has only been tested on Linux, which may be narrower than build system options elsewhere.

## Test and Build Signals
There are no direct tests. Indirect validation comes from successful builds and lit checks for the architecture matrix described by the CMake configuration and CI files.
