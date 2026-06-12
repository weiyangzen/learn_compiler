# Research: sources/llvm-project/openmp/runtime/src/kmp_version.h

## Purpose
This header centralizes libomp version constants, magic string formatting, exported version symbols, and print routine declarations. It gives both runtime code and external binary-inspection workflows a consistent version metadata contract.

## Important APIs/data structures
The key macros are `KMP_VERSION_MINOR`, `KMP_VERSION_MAGIC_STR`, `KMP_VERSION_MAGIC_LEN`, `KMP_VERSION_PREF_STR`, and `KMP_VERSION_PREFIX`. The header declares integer constants for runtime and OpenMP versions plus many `extern char const __kmp_version_*[]` strings. It declares `__kmp_print_version_1()` and `__kmp_print_version_2()` with C linkage when included from C++.

## Control flow
This header has no runtime control flow. At preprocessing time it requires `KMP_VERSION_MAJOR` to already be defined, sets the minor version to zero, and wraps declarations in `extern "C"` for C++ consumers.

## Dependencies
Consumers must provide `KMP_VERSION_MAJOR` from the build configuration. The declared symbols are defined across version, OpenMP API, lock, nested-stat, and language-binding related runtime translation units, with `kmp_version.cpp` providing the primary version strings.

## Integration points
`kmp_version.cpp` uses these declarations and formatting macros to define binary-visible strings. Other runtime subsystems can print or expose version data by referencing the declared constants. The magic prefix is intended for `strings libomp.so | grep "@(#)"` style extraction.

## Risks
Changing `KMP_VERSION_MAGIC_STR` or `KMP_VERSION_MAGIC_LEN` can break version-string parsing and the callers that skip the prefix by fixed length. Missing `KMP_VERSION_MAJOR` is a hard build error. Declared symbols that are conditionally defined elsewhere must remain aligned with the build feature set to avoid link failures.

## Test/build signals
Builds should fail early if `KMP_VERSION_MAJOR` is absent. Link tests across normal, stub, debug, and compatibility configurations should verify every referenced `__kmp_version_*` symbol is defined. Binary inspection can verify the magic-prefixed strings remain present.
