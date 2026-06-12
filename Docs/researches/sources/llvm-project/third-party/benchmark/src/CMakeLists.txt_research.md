# Research: sources/llvm-project/third-party/benchmark/src/CMakeLists.txt

## Purpose
Defines the CMake build for the benchmark C++ library, the companion `benchmark_main` library, optional platform libraries, install/export metadata, pkg-config generation, and documentation installation.

## Important APIs/Data Structures
Key CMake targets are `benchmark`, alias `benchmark::benchmark`, `benchmark_main`, and alias `benchmark::benchmark_main`. Important variables include `SOURCE_FILES`, `BENCHMARK_MAIN`, `BENCHMARK_CXX_LINKER_FLAGS`, `PFM_FOUND`, `HAVE_PTHREAD_AFFINITY`, `HAVE_LIB_RT`, `BUILD_SHARED_LIBS`, `BENCHMARK_ENABLE_INSTALL`, and Doxygen-related options.

## Control Flow
CMake globs source/header files, removes `benchmark_main.cc` from the main library source list, creates `benchmark`, applies version and include directories, links optional libraries, then creates `benchmark_main` from `benchmark_main.cc` linked against `benchmark`. It configures package files and conditionally installs targets, headers, CMake config files, pkg-config files, and docs.

## Dependencies
Depends on CMake's `GNUInstallDirs` and `CMakePackageConfigHelpers`, `Threads::Threads`, optional `PFM::libpfm`, optional `rt`, Windows `shlwapi`, Solaris `kstat`, project-level version variables, and templates under `cmake/`.

## Integration Points
This is the native build entry point for sources under `src/` and headers under `include/benchmark`. Downstream CMake consumers use installed/exported `benchmark::benchmark` and `benchmark::benchmark_main` targets.

## Risks
`file(GLOB)` can miss newly added source files until CMake reconfiguration, depending on generator behavior. Optional definitions such as `HAVE_LIBPFM` and `BENCHMARK_HAS_PTHREAD_AFFINITY` change compiled behavior. Static builds must propagate `BENCHMARK_STATIC_DEFINE` publicly to avoid incorrect export attributes.

## Test/Build Signals
Signals include successful library and `benchmark_main` builds, installed package discovery via `find_package`, correct pkg-config output, platform-specific linkage success, and Doxygen/doc install paths when enabled.
