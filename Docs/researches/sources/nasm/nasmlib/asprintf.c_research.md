# Research: sources/nasm/nasmlib/asprintf.c

## Purpose
Implements NASM variants of `asprintf`/`vasprintf` that return allocated strings directly and optionally reserve a zeroed prefix before the string.

## Important APIs/Data Structures
Exports `nasm_vaxprintf`, `nasm_vasprintf`, `nasm_axprintf`, and `nasm_asprintf`. Uses `_nasm_last_string_size` to publish the formatted string size including NUL.

## Control Flow
`nasm_vaxprintf` copies the `va_list`, probes length with `vsnprintf(NULL, 0, ...)`, allocates `extra + bytes`, zeroes the prefix, formats into the string tail, and asserts expected length. Vararg wrappers manage `va_start`/`va_end`.

## Dependencies
Depends on `compiler.h`, `nasmlib.h`, `alloc.h`, `vsnprintf`, and NASM allocation/assertion helpers.

## Integration Points
Used where NASM needs formatted dynamic strings, including structures with a header immediately preceding flexible string data.

## Risks
Assumes C99-compatible `vsnprintf` length behavior. The `extra` region is not included in last-string-size, so callers must account for it separately.

## Test/Build Signals
Tests should cover normal formatting, empty strings, prefix zeroing, and `nasm_last_string_size()` values after each API.
