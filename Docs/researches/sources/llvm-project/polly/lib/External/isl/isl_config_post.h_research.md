# Research: sources/llvm-project/polly/lib/External/isl/isl_config_post.h

## Purpose

`isl_config_post.h` normalizes platform and compiler feature differences after configuration. It supplies fallbacks or aliases for attributes, bit-scan functions, case-insensitive string comparison, `snprintf`, and warn-unused annotations.

## Important APIs/Data Structures

- Defines `__attribute__(x)` away when GNU-style attributes are unavailable.
- Includes `<strings.h>` when configured declarations require it.
- Maps `ffs` to `__builtin_ffs` or `isl_ffs` depending on detected platform support.
- Maps `strcasecmp`, `strncasecmp`, and `snprintf` to Microsoft-compatible names when needed.
- Defines `WARN_UNUSED` to `GCC_WARN_UNUSED_RESULT` when available, or empty otherwise.

## Control Flow

The header is entirely preprocessor-driven. Configuration macros such as `HAVE_DECL_FFS`, `HAVE_DECL___BUILTIN_FFS`, `HAVE_DECL__BITSCANFORWARD`, and related string-function checks select the appropriate declarations and aliases.

## Dependencies

It depends on generated configuration macros being defined before inclusion. Some branches include `<strings.h>`, and one branch declares `int isl_ffs(int i)` for platforms that need isl's fallback implementation.

## Integration Points

This file is included after generated configuration setup so the rest of isl can call portable names like `ffs`, `strcasecmp`, and `WARN_UNUSED` without littering source files with platform checks.

## Risks

Incorrect configuration macros can create conflicting declarations or map a function to an unavailable implementation. Defining `__attribute__` as a macro can conflict with compilers that partially support attributes unless guarded correctly. The `_snprintf` alias has historical semantic differences from C99 `snprintf` on some runtimes.

## Test/Build Signals

Build signals include clean compilation on GCC/Clang, MSVC-like environments, and platforms lacking `ffs` or POSIX string comparison declarations. Runtime signals are minimal; platform smoke tests should cover code paths using `ffs` and case-insensitive comparisons.
