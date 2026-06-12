# Research: sources/llvm-project/openmp/runtime/src/kmp_version.cpp

## Purpose
This file defines libomp's compiled-in version metadata and the runtime routines that print version information when `KMP_VERSION` diagnostics are requested. It turns build macros into stable strings embedded in the binary, including library type, link type, build compiler, OpenMP version, and optional target environment data.

## Important APIs/data structures
The exported constants include `__kmp_version_major`, `__kmp_version_minor`, `__kmp_version_build`, `__kmp_openmp_version`, `__kmp_copyright`, and several `__kmp_version_*` strings declared by `kmp_version.h`. The main callable APIs are `__kmp_print_version_1()` and `__kmp_print_version_2()`. Helper macros stringify compiler and build information, choose `KMP_LIB_TYPE`, `KMP_LINK_TYPE`, `KMP_LIBRARY`, and construct strings with the `KMP_VERSION_PREFIX` magic marker.

## Control flow
Compile-time preprocessor branches identify the compiler family and runtime form. `__kmp_print_version_1()` is guarded by the static `__kmp_version_1_printed` flag so it prints only once, initializes a `kmp_str_buf_t`, appends version lines after skipping the magic prefix, conditionally appends GOMP, debug barrier, lock, and affinity information, prints the assembled buffer, and frees it. `__kmp_print_version_2()` currently only enforces its own once-only guard.

## Dependencies
The file includes `kmp.h`, `kmp_io.h`, and `kmp_version.h`. It depends on runtime globals and macros such as `__kmp_env_consistency_check`, `__kmp_barrier_type_name`, barrier branch/pattern arrays, `__kmp_version_alt_comp`, `__kmp_version_omp_api`, affinity support macros, `__kmp_affinity`, `__kmp_printf`, and string-buffer helpers.

## Integration points
Serial runtime initialization calls `__kmp_print_version_1()`, and parallel initialization may call `__kmp_print_version_2()`. The version strings are also discoverable from binaries via the magic prefix used by `kmp_version.h`, and the old copyright symbol remains for compatibility with Intel Thread Checker/Profiler style tooling.

## Risks
The copyright/version string format is explicitly compatibility-sensitive and should not be casually changed. Compiler detection relies on build macros being correct; unknown compilers fall back to a warning and `"unknown compiler"`. The once-only guards are plain static integers, so concurrent first calls would be benign for output duplication risk but not implemented as atomic synchronization.

## Test/build signals
Build coverage should confirm all compiler/platform macro combinations compile, especially `KMP_STUB`, `KMP_DYNAMIC_LIB`, `KMP_MIC`, `KMP_GOMP_COMPAT`, `KMP_DEBUG`, and affinity-enabled builds. Runtime smoke tests can set `KMP_VERSION` and check that version lines print once and omit the magic prefix.
