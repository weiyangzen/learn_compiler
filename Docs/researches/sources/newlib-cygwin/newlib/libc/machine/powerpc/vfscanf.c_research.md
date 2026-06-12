# Research: sources/newlib-cygwin/newlib/libc/machine/powerpc/vfscanf.c

## Purpose
Provides the PowerPC machine-specific `vfscanf` family implementation, adding vector scanning and SPE fixed-point input handling to the standard scanf engine.

## Important APIs/Data Structures
Exports `vfscanf`, `__svfscanf`, `_vfscanf_r`, and `__svfscanf_r`. Important flags include `LONG`, `LONGDBL`, `SHORT`, `SUPPRESS`, `VECTOR`, `FIXEDPOINT`, and `SIGNED`. It uses `vec_union` as a 16-byte temporary vector sink and fixed-size numeric buffer `BUF`.

## Control Flow
The scanner walks the format string, skips input whitespace when allowed, builds conversion descriptors, reads characters through `BufferEmpty`/`__srefill`, accumulates integer or floating tokens, converts them with `_strtol_r`/`_strtoul_r`/`_strtod_r` or SPE fixed-point converters, and writes results unless assignment is suppressed. Vector conversions loop over element lanes and commit the assembled vector at the end.

## Dependencies
Includes `_ansi.h`, `reent.h`, `newlib.h`, ctype/stdio/stdlib/limits/wchar/string/stdarg headers, `local.h`, and `floatio.h` for floating scans.

## Integration Points
Integrates with newlib stdio input and the PowerPC SPE fixed-point conversion files. It is the input-side counterpart to `vfprintf.c` for vector and fixed-point format extensions.

## Risks
Risks include buffer truncation for long numeric tokens, exponent adjustment logic, return-count semantics on match/input failure, vector lane commitment after partial scans, and fixed-point signedness/width shifts.

## Test/Build Signals
Build signals include floating versus no-floating, long-long, vector, and `__SPE__` configurations. Tests should cover EOF/match failure, assignment suppression, integer bases, floating exponent extremes, vector reads, and fixed-point `%r/%R` into short/int/long destinations.
