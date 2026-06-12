# Research: sources/llvm-project/openmp/runtime/src/kmp_wait_release.cpp

## Purpose
This file provides out-of-line wait/release entry points and explicit template instantiations for selected wait flag variants. The implementation keeps heavy wait/release logic in `kmp_wait_release.h` while exporting concrete functions used by other runtime files.

## Important APIs/data structures
The main APIs are `__kmp_wait_64(kmp_info_t *, kmp_flag_64<> *, int, ...)` and `__kmp_release_64(kmp_flag_64<> *)`. When monitor-wait support is compiled in, it also defines templated wrappers `__kmp_mwait_32`, `__kmp_mwait_64`, `__kmp_atomic_mwait_64`, and `__kmp_mwait_oncore`, with explicit instantiations for the flag shapes used by the runtime.

## Control flow
`__kmp_wait_64()` branches on `final_spin` to invoke `__kmp_wait_template` with a compile-time boolean, preserving optimized paths for final versus non-final waits. `__kmp_release_64()` delegates directly to `__kmp_release_template`. Monitor-wait wrappers are one-line adapters to `__kmp_mwait_template`.

## Dependencies
The file includes `kmp_wait_release.h`, which supplies `kmp_info_t`, flag classes, wait/release templates, ITT argument macros, and monitor-wait helpers. Conditional compilation depends on `KMP_HAVE_MWAIT` and `KMP_HAVE_UMWAIT`.

## Integration points
Barrier and synchronization code can call the concrete `__kmp_wait_64` and `__kmp_release_64` symbols without instantiating templates in each translation unit. The mwait instantiations connect CPU monitor-wait support in the generic template to concrete flag types.

## Risks
The file is thin, so most behavioral risk lives in the included templates. Incorrect explicit instantiation coverage can surface as link errors only under specific feature combinations. The `final_spin` runtime flag is converted into template parameters, so adding new behavior must update both branches consistently.

## Test/build signals
Builds should cover configurations with and without `KMP_HAVE_MWAIT`/`KMP_HAVE_UMWAIT`. Synchronization tests that exercise 64-bit barriers validate the exported wait/release path, while monitor-wait capable targets validate the optional instantiations.
