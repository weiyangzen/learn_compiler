# Research: sources/rust/src/ci/docker/scripts/cmake.sh

## Purpose
This script builds and installs CMake 3.20.3 for older Docker images whose system CMake is too old for LLVM.

## Important APIs/Data Structures
`CMAKE=3.20.3` pins the Kitware release. The local `hide_output` helper captures configure and build logs in `/tmp/cmake_build.log`.

## Control Flow
The script downloads a CMake source tarball, extracts it, creates `cmake-build`, runs the upstream `configure`, builds with all processors, installs, and removes build and source directories.

## Dependencies
It depends on curl, tar, a working C/C++ compiler, Make, and permission to install into the default prefix.

## Integration Points
The installed CMake is used by later LLVM, Clang, compiler-rt, and related native builds in the CI image.

## Risks
Because it installs globally, it may shadow system CMake. The script is unnecessary on Ubuntu 22.04 or newer, so accidental use can add image build time without benefit.

## Test/Build Signals
Successful `make install` and later CMake-driven LLVM configuration are the practical validation signals.
