# Research: sources/nasm/config/msvc.h

## Purpose
Supplies hand-written configuration defines for Microsoft Visual C++ builds in place of Autoconf-generated `config.h`.

## Important APIs/data structures
Defines feature macros for headers, functions, types, endian behavior, `inline`, and `restrict`. It conditionally maps older MSVC names such as `_access`, `_fileno`, `_snprintf`, `_stricmp`, and `_strnicmp`.

## Control flow
Preprocessor conditionals select capabilities by `_MSC_VER`, with version thresholds for `inttypes.h`, `stdbool.h`, `strnlen`, `uintptr_t`, `_Bool`, and `restrict`.

## Dependencies
Consumed by NASM's compiler configuration layer when building under MSVC. It mirrors variables expected from `config.h.in`.

## Integration points
Allows Windows/MSVC builds to use the same portability checks as Autoconf platforms. NASM library code checks these macros to choose fallback implementations.

## Risks
Feature assumptions can drift from actual MSVC behavior. The `vsnprint` mapping appears typo-prone because the standard function name is `vsnprintf`.

## Test/build signals
Primary validation is compiling with supported MSVC versions. Runtime smoke tests should cover file APIs, string compare fallbacks, formatting functions, and 64-bit file positioning.
