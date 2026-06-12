# Research: sources/newlib-cygwin/newlib/libc/machine/powerpc/atosfix32.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/powerpc/atosfix32.c` provides PowerPC SPE-only convenience conversion wrappers for `atosfix32`, converting a string to a signed 32-bit fixed-point value.

## Important APIs and Data Structures

The exported APIs are `atosfix32(const char *)` when `_REENT_ONLY` is not set and `_atosfix32_r(struct _reent *, const char *)` for reentrant callers. Both delegate to `strtosfix32` or its reentrant form with a null end-pointer.

## Control Flow

When `__SPE__` is defined, the reentrant wrapper calls the corresponding `strtosfix32_r` conversion helper. The non-reentrant wrapper is compiled only outside `_REENT_ONLY` and calls `strtosfix32` directly.

## Dependencies

The file depends on `__SPE__`, `<stdlib.h>`, `<_ansi.h>`, `struct _reent`, and the fixed-point conversion functions declared through PowerPC machine stdlib interfaces.

## Integration Points

These wrappers are included by the PowerPC machine build when SPE support is configured, and they expose shorter `ato*fix*` APIs over the more general `strto*fix*` conversion layer.

## Risks

The major risk is that the wrapper hides end-pointer information, so callers cannot distinguish trailing text. Build guards must also agree with header declarations, or SPE builds may expose declarations without definitions.

## Test and Build Signals

Build signals are symbol presence only in SPE-enabled multilibs. Runtime signals are parity with `strtosfix32(s, NULL)` for valid values, saturation, NaN/domain handling, and errno behavior inherited from the delegated conversion.
