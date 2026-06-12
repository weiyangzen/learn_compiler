# Research: sources/llvm-project/openmp/runtime/src/kmp_config.h.cmake

## Purpose

`kmp_config.h.cmake` is the CMake template for the OpenMP runtime's generated `kmp_config.h`. It translates CMake feature probes and build options into preprocessor macros consumed throughout the runtime, including debug, assertions, tools support, lock and scheduling features, platform capabilities, version information, and library mode.

## Important APIs/Data Structures

The file is macro-only. Important configured macros include `DEBUG_BUILD`, `RELWITHDEBINFO_BUILD`, `LIBOMP_USE_ITT_NOTIFY`, `LIBOMP_USE_VERSION_SYMBOLS`, `LIBOMP_STATS`, `LIBOMP_USE_DEBUGGER`, `LIBOMP_OMPT_SUPPORT`, `LIBOMP_OMPD_SUPPORT`, `LIBOMP_ENABLE_ASSERTIONS`, `LIBOMP_USE_HWLOC`, `LIBOMP_ENABLE_SHARED`, `LIBOMP_HAVE_*` feature probes, `OPENMP_ENABLE_LIBOMPTARGET`, `KMP_ARCH_STR`, `KMP_LIBRARY_FILE`, and `KMP_VERSION_MAJOR/MINOR`.

It maps many `LIBOMP_*` names to runtime-facing `KMP_*`, `USE_*`, `OMPT_*`, and `OMP_*` names such as `KMP_STATS_ENABLED`, `USE_DEBUGGER`, `OMPT_SUPPORT`, `OMPD_SUPPORT`, `KMP_USE_ASSERT`, `KMP_USE_HWLOC`, and `KMP_DYNAMIC_LIB`.

## Control Flow

CMake substitutes `#cmakedefine01` values as `0` or `1`. The preprocessor then derives secondary flags: it disables ITT API use when not configured, defines cache-line size by architecture, enables `BUILD_I8` off 32-bit targets, enables load balancing except on MIC/Haiku, enables thread-local GTID except on Windows/Darwin, defines `KMP_STUB` for stub builds, defines `KMP_DEBUG` for debug or rel-with-deb-info builds, and enables shared-memory support for Unix dynamic libraries except Android.

## Dependencies

The generated header includes `kmp_platform.h`, which supplies platform and architecture macros such as `KMP_ARCH_PPC64`, `KMP_ARCH_AARCH64_A64FX`, `KMP_32_BIT_ARCH`, `KMP_OS_WINDOWS`, `KMP_OS_UNIX`, and related predicates. It also depends on CMake variables populated by the OpenMP build system and feature-detection checks.

## Integration Points

This generated header is one of the earliest configuration inputs for runtime sources. Files such as `kmp_debugger.cpp` gate entire compilation units on `USE_DEBUGGER`, debug/assertion code depends on `KMP_DEBUG` and `KMP_USE_ASSERT`, OMPT/OMPD code depends on `OMPT_SUPPORT` and `OMPD_SUPPORT`, and many platform-specific paths depend on `KMP_DYNAMIC_LIB`, `KMP_USE_SHM`, and feature-probe macros.

## Risks

Incorrect CMake probe values can silently compile the wrong runtime surface. `KMP_DEBUG` is enabled for both `DEBUG_BUILD` and `RELWITHDEBINFO_BUILD`, which affects tracing/assertion code size and behavior. Shared-memory support is derived from OS and dynamic-library status, so Android and static builds intentionally differ. Version-symbol and debugger macros affect exported ABI and external debugger/tool compatibility.

## Test/Build Signals

Configure-time signals should show the expected `LIBOMP_*` options and detected headers/intrinsics. Build matrices should cover debug, release, rel-with-deb-info, shared/static, OMPT/OMPD on/off, debugger on/off, stubs, and representative architectures for `CACHE_LINE`. A useful validation is preprocessing selected runtime files to confirm derived macros such as `KMP_DEBUG`, `USE_DEBUGGER`, `KMP_USE_SHM`, and `KMP_TDATA_GTID` match the intended configuration.
