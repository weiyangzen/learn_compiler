# Research: sources/newlib-cygwin/newlib/libc/stdio/nano-svfprintf.c

## Purpose
Builds the string-only nano `vfprintf` variant by defining `STRING_ONLY` and including `nano-vfprintf.c`.

## Important APIs/Data Structures
It does not define standalone functions itself; it changes the included implementation so `_VFPRINTF_R` maps to `_svfprintf_r` and string-output helpers are compiled.

## Control Flow
The preprocessor defines `STRING_ONLY`, then compiles the shared nano formatter body in string-stream mode. All runtime control flow comes from the included file.

## Dependencies
Depends entirely on `nano-vfprintf.c` and its included private headers.

## Integration Points
Provides the narrow string-backed nano formatting entry points used by `sprintf`, `snprintf`, and related internal callers.

## Risks
Because it includes a C file, any macro leakage or include-order change alters the generated variant. It must stay aligned with the non-string nano formatter.

## Test/Build Signals
Build signal is distinct object generation for the string-only variant without duplicate symbol conflicts; runtime signals come from sprintf-family tests.
