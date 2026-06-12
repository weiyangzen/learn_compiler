# Research: sources/llvm-project/polly/cmake/FindISL.cmake

## Purpose
Finds an external libisl installation and exposes it as an imported CMake interface target named `ISL`.

## Important APIs/data structures
Uses `find_package(PkgConfig REQUIRED)`, `pkg_search_module(ISL isl)`, `ISL_INCLUDE_DIRS`, `ISL_LIBRARIES`, `ISL_LIBRARY_DIRS`, `ISL_CFLAGS`, and `ISL_CFLAGS_OTHER`. Creates `add_library(ISL INTERFACE IMPORTED)`.

## Control flow
The module queries pkg-config for `isl`, fails with a fatal error if not found, appends include directories to the imported target, resolves each named library with `find_library` using pkg-config library directories as hints, and appends compile options from pkg-config flags.

## Dependencies
Requires pkg-config and a system `isl` package with usable `.pc` metadata. CMake consumers rely on the imported `ISL` target.

## Integration points
Used when `POLLY_BUNDLED_ISL` is off in the top-level Polly build. Its target is also represented in generated Polly CMake package config.

## Risks
`find_library(... NO_DEFAULT_PATH)` can fail if pkg-config returns library names without matching hinted directories. The module assumes `ISL_FOUND` equals `1`.

## Test/build signals
Successful configure with `POLLY_BUNDLED_ISL=OFF` and later target link lines containing ISL include, library, and compile options validate this module.
