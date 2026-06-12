# Research: sources/nasm/config/unconfig.h

## Purpose
Provides generated fallback definitions for compiler attribute helper macros when a configured compiler does or does not support specific attributes.

## Important APIs/data structures
Defines attribute wrapper macros such as `alloc_size_func1`, `alloc_size_func2`, `format_func3`, `const_func`, `pure_func`, `noreturn_func`, `never_null`, `malloc_func`, `unlikely_func`, and pointer variants.

## Control flow
The file is pure preprocessor logic. Each macro is defined to an `ATTRIBUTE(...)` expansion when the corresponding `HAVE_FUNC_ATTRIBUTE_*` or `HAVE_FUNC_PTR_ATTRIBUTE_*` macro exists, otherwise it expands to nothing.

## Dependencies
Generated from `config/config.h.in` by `autoconf/unconfig.pl` and depends on `ATTRIBUTE` from `autoconf/attribute.h` or compiler configuration.

## Integration points
Included by compiler portability headers so NASM source can annotate functions without scattering compiler-specific conditionals.

## Risks
Generated content must match Autoconf probes in `pa_common_attributes.m4`. Stale macros can hide useful diagnostics or apply unsupported attributes.

## Test/build signals
Build matrix across GCC, Clang, MSVC-like, and unknown compilers validates attribute fallbacks. Regeneration should be checked after changing Autoconf attribute probes.
