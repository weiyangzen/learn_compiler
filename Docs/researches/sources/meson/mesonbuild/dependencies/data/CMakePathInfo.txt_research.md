# Research: sources/meson/mesonbuild/dependencies/data/CMakePathInfo.txt

## Purpose
This CMake template gathers CMake's own package-search path state for Meson's CMake dependency detector. It exports prefix/framework/app bundle paths, CMake root, sysroot, find-root paths, and architecture library suffixes.

## Important APIs and Data Structures
The script emits `MESON_ARCH_LIST`, `MESON_PATHS_LIST`, `MESON_CMAKE_ROOT`, `MESON_CMAKE_SYSROOT`, and `MESON_FIND_ROOT_PATH`. It builds `TMP_PATHS_LIST` from CMake variables and matching environment variables, and builds `LIB_ARCH_LIST` from implicit `/lib/*-gnu*` directories when `CMAKE_LIBRARY_ARCHITECTURE_REGEX` is set.

## Control Flow
The template sets a minimum CMake version matching the running CMake version variables, appends all relevant CMake and environment search path variables into `TMP_PATHS_LIST`, optionally scans `/lib` for architecture-specific directories, assigns Meson-prefixed variables, and prints the paths with `message(STATUS ...)`.

## Dependencies
It depends on CMake built-ins such as `cmake_minimum_required`, `list(APPEND)`, `file(GLOB)`, `foreach`, and `set`, plus standard CMake variables like `CMAKE_PREFIX_PATH`, `CMAKE_ROOT`, `CMAKE_SYSROOT`, and `CMAKE_FIND_ROOT_PATH`.

## Integration Points
`CMakeDependency._get_cmake_info()` runs this template and parses the resulting variables through `CMakeTraceParser`. The resulting `CMakeInfo` is cached per machine and feeds preliminary dependency search and architecture retry behavior.

## Risks
The `/lib/*-gnu*` scan is Unix-specific and only runs when CMake exposes an architecture regex. Environment paths can contain separators and platform-specific drive syntax, so Python-side post-processing must split them carefully. Empty or nonexistent paths are filtered later, not in this template.

## Test and Build Signals
Signals include trace variables for Meson path lists and debug output showing module search paths, CMake root, architectures, and common lib search paths. Tests should cover environment path inclusion, sysroot/find-root handling, and architecture directory detection.
