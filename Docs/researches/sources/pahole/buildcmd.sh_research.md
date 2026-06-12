# Research: sources/pahole/buildcmd.sh

## Purpose
`buildcmd.sh` is a minimal build helper for configuring and building the pahole source tree in a `build` directory with CMake release settings and parallel `make`.

## Important APIs/Data Structures
- Commands: `mkdir build`, `cd build`, `cmake -DCMAKE_BUILD_TYPE=Release ..`, `cd ..`, and `make -j $(getconf _NPROCESSORS_ONLN) -C build`.
- It uses `getconf _NPROCESSORS_ONLN` to select the parallel build job count.

## Control Flow
The script creates `build`, runs CMake from inside that directory against the parent source directory, returns to the original directory, and invokes `make` in the build directory with one job per online processor.

## Dependencies
It depends on POSIX `sh`, CMake, Make, `getconf`, and the system development libraries discovered by the CMake modules such as DWARF/libelf, argp, and obstack.

## Integration Points
This script is a convenience wrapper around the repository's CMake build. Its success depends on the find modules in `sources/pahole/cmake/modules`, including the files covered by this work item.

## Risks
`mkdir build` fails if the directory already exists. There is no `set -e`, so failures may cascade into later commands. It assumes a Makefile generator rather than Ninja or another CMake generator. It does not quote paths, so source paths with spaces are unsafe.

## Test/Build Signals
Expected signals are a populated `build` directory, successful CMake configuration with Release build type, and a successful `make` exit. Re-running in an existing build directory is a negative signal because the first command can fail.
