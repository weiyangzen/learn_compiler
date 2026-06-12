# Research: sources/llvm-project/openmp/runtime/src/kmp_ftn_stdcall.cpp

## Purpose

`kmp_ftn_stdcall.cpp` conditionally instantiates the shared Fortran OpenMP entry implementation for `__stdcall` linkage. This is primarily a Windows ABI variant where Fortran/OpenMP callers expect stdcall-decorated functions rather than the default calling convention.

## Important APIs and Data Structures

- `__kmp_version_ftnstdcall` records whether stdcall Fortran support is enabled in the build.
- `USE_FTN_STDCALL` is the controlling build macro. When defined, it supplies the `KMP_FTN_ENTRIES` mode.
- `FTN_STDCALL` is set to `KMP_STDCALL`, so every included entry body uses the stdcall calling convention.
- `KMP_FTN_ENTRIES` is set to `USE_FTN_STDCALL`, allowing the build system to choose the exact spelling convention while this file chooses the calling convention.

No local OpenMP API bodies are handwritten here; the bodies are included from `kmp_ftn_entry.h`.

## Control Flow

Compilation has two modes:

1. Always include `kmp.h` and define the version string.
2. If `USE_FTN_STDCALL` is absent, emit only the version string ending in `"no"`.
3. If `USE_FTN_STDCALL` is present, emit a version string ending in `"yes"`, define `FTN_STDCALL` and `KMP_FTN_ENTRIES`, and include `kmp_ftn_entry.h` plus `kmp_ftn_os.h`.

The file includes `kmp_ftn_entry.h` before `kmp_ftn_os.h`; this is notable because `kmp_ftn_entry.h` itself only requires `FTN_STDCALL` at the top, and name macros are needed by the time function definitions are expanded.

## Dependencies

This file depends on:

- `kmp.h` for `KMP_STDCALL`, `KMP_VERSION_PREFIX`, and platform/runtime macros.
- `USE_FTN_STDCALL` from the build configuration.
- `kmp_ftn_entry.h` for entry implementations.
- `kmp_ftn_os.h` for symbol-name mappings.

## Integration Points

The translation unit adds a second Fortran ABI surface next to non-stdcall Fortran support. It reuses the same implementation body as other Fortran modes, so runtime behavior stays aligned while the linker-visible calling convention changes.

It also contributes version metadata that can be inspected to determine whether stdcall Fortran support was built in.

## Risks

- If `USE_FTN_STDCALL` is configured with the wrong `KMP_FTN_ENTRIES` value, this file can emit stdcall symbols with the wrong spelling.
- Because the stdcall variant textually includes the shared implementation, any signature-sensitive changes in `kmp_ftn_entry.h` can affect ABI decoration.
- If both stdcall and non-stdcall objects export colliding plain symbols on a platform, link-time duplicate definitions are possible; the build configuration must keep variants distinct.

## Test/Build Signals

- Builds with `USE_FTN_STDCALL` should export stdcall-decorated Fortran OpenMP APIs and report `Fortran __stdcall OMP support: yes`.
- Builds without `USE_FTN_STDCALL` should compile this file without emitting the full Fortran entry set.
- ABI/link tests from a stdcall Fortran caller are the main functional signal.
