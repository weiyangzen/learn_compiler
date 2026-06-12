# Research: sources/newlib-cygwin/newlib/libc/stdio/nano-vfscanf_float.c

## Purpose
Implements optional floating-point conversions for nano scanf.

## Important APIs/Data Structures
Exports weak `_scanf_float`. Uses `struct _scan_data_t`, `_strtod_r`, `_strtol_r`, float parser flags, and refill/ungetc callbacks.

## Control Flow
The parser reads a possible sign, digits, decimal point, exponent, and special NaN/Inf forms into the scan buffer while respecting width. It converts the accepted token with `_strtod_r`, stores into the requested float/double destination unless assignment is suppressed, and pushes back the first non-consumed character.

## Dependencies
Depends on ctype, math support, `_strtod_r`, `_strtol_r` for NaN payload handling, and `nano-vfscanf_local.h`.

## Integration Points
Called from the nano scan core for floating conversions when the weak symbol is linked into the image.

## Risks
Float token recognition must avoid consuming characters that do not belong to the conversion. NaN/Inf spellings, exponent rollback, width limits, and assignment suppression all affect scanf compatibility.

## Test/Build Signals
Runtime signals include `%f`, `%e`, `%g`, uppercase variants, width-limited floats, NaN/Inf, exponent failures, suppressed assignments, and integer-only builds where float scanning is absent.
