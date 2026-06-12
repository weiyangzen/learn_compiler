# Research: sources/newlib-cygwin/newlib/libc/stdio/vfiprintf.c

## Purpose

`vfiprintf.c` builds the integer-only `vfprintf` engine by defining `INTEGER_ONLY` and including `vfprintf.c`. It is a macro-selected compilation unit, not an independent implementation.

## Important APIs and Data Structures

- `INTEGER_ONLY` changes the included implementation's symbol mapping.
- Included `vfprintf.c` emits `vfiprintf`, `_vfiprintf_r`, and, under string-only consumers, `_svfiprintf_r`.
- The data structures and flags are inherited from `vfprintf.c`, including synthetic `FILE` output, integer formatting flags, and optional positional argument tables.

## Control Flow

At preprocessing time, `INTEGER_ONLY` selects `VFPRINTF` as `vfiprintf` and `_VFPRINTF_R` as `_vfiprintf_r` instead of the full `vfprintf` names. It also prevents `FLOATING_POINT` from being enabled through the normal full-format branch. Runtime control flow is therefore the `vfprintf.c` scanner and emitter minus floating conversions.

## Dependencies

The only direct dependency is `vfprintf.c`. Through that include, this unit depends on stdio internals, reentrancy support, `fvwrite.h`, `vfieeefp.h`, locale/long-long configuration, and `local.h`.

## Integration Points

Integer-only wrappers such as `viprintf.c`, `vsiprintf.c`, `vsniprintf.c`, `vasiprintf.c`, and `vdiprintf.c` call the symbols produced by this include pattern.

## Risks

Because this file includes a `.c` file, macro hygiene is the main risk. Changes to `vfprintf.c` must preserve the `INTEGER_ONLY` symbol mapping and avoid assuming floating-point state exists. Duplicate symbol problems can occur if build rules compile both macro variants incorrectly.

## Test and Build Signals

Build signals include separate objects for full and integer-only formatted output with no symbol collisions. Runtime signals include correct integer, string, character, pointer, width, precision, and padding behavior while avoiding floating-point conversion linkage.
