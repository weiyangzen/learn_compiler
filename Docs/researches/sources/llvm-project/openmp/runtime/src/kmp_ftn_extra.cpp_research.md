# Research: sources/llvm-project/openmp/runtime/src/kmp_ftn_extra.cpp

## Purpose

`kmp_ftn_extra.cpp` instantiates the shared Fortran entry implementation for the "extra" non-stdcall linkage variant. It chooses a Fortran symbol convention based on platform and then includes `kmp_ftn_os.h` plus `kmp_ftn_entry.h` to emit the actual exported API functions.

## Important APIs and Data Structures

- `KMP_FTN_ENTRIES` is defined as:
  - `KMP_FTN_PLAIN` on Windows.
  - `KMP_FTN_APPEND` on Unix.
- `FTN_STDCALL` is defined as empty, so generated entries use the default C/C++ calling convention.
- `__kmp_version_ftnextra` records whether this build includes Fortran "extra" OpenMP support.

No local runtime functions are implemented directly in this file; all public API bodies come from the included shared implementation.

## Control Flow

Compilation is the main control flow:

1. Include `kmp.h` and `kmp_affinity.h`.
2. Select `KMP_FTN_ENTRIES` from `KMP_OS_WINDOWS` or `KMP_OS_UNIX`.
3. Build `__kmp_version_ftnextra` as a static version/status string.
4. If `KMP_FTN_ENTRIES` was defined, define `FTN_STDCALL` as empty and include `kmp_ftn_os.h` followed by `kmp_ftn_entry.h`.
5. If no supported platform macro selected an entry mode, the version string reports `"no"` and no Fortran entry bodies are emitted.

## Dependencies

This file directly includes:

- `kmp.h` for platform macros, runtime declarations, version-prefix macros, and OpenMP runtime types.
- `kmp_affinity.h` because the shared Fortran body includes affinity APIs and expects affinity declarations.
- `kmp_ftn_os.h` for public symbol-name mappings.
- `kmp_ftn_entry.h` for the generated Fortran entry definitions.

It depends on platform macros such as `KMP_OS_WINDOWS` and `KMP_OS_UNIX`.

## Integration Points

`kmp_ftn_extra.cpp` is one of the translation units that materializes the macro-parametric Fortran API body. On Unix it produces appended-underscore Fortran symbols such as `omp_get_num_threads_`; on Windows it produces plain symbols such as `omp_get_num_threads`.

The version string integrates with the runtime's version reporting infrastructure but is explicitly noted as not printed when `KMP_VERSION=1`.

## Risks

- Platform selection is coarse: if neither `KMP_OS_WINDOWS` nor `KMP_OS_UNIX` is true, this translation unit silently emits no entry functions.
- Include order matters. `kmp_ftn_os.h` must see `KMP_FTN_ENTRIES`, and `kmp_ftn_entry.h` must see `FTN_STDCALL`.
- Because the implementation is included textually, changes to `kmp_ftn_entry.h` can change this object's exported ABI.

## Test/Build Signals

- Build output or symbol inspection should show extra Fortran symbols for the expected platform convention.
- Runtime version metadata should contain `Fortran "extra" OMP support: yes` when the platform defines an entry mode.
- Link tests using Fortran object naming conventions should resolve through this translation unit on supported platforms.
