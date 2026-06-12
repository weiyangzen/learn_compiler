# Research: sources/newlib-cygwin/include/coff/aux-coff.h

## Purpose
`coff/aux-coff.h` adjusts generic internal COFF and M68K COFF definitions for Apple A/UX. It overrides section type constants and names to match A/UX conventions.

## Important APIs/Data Structures
The header includes `coff/internal.h` and `coff/m68k.h`, then redefines `STYP_LIB`, `STYP_INIT`, `STYP_IDENT`, `STYP_OVER`, `STYP_INFO`, and `_LIB`. It does not introduce new structures.

## Control Flow
Preprocessing first imports the generic and M68K definitions, then uses `#undef`/`#define` to replace section semantics. Consumers that include this header see A/UX-specific section classifications rather than the generic values.

## Dependencies
It depends directly on `coff/internal.h` and `coff/m68k.h`. Its correctness depends on being included in contexts that intentionally target A/UX, because it mutates shared macro names.

## Integration Points
A/UX BFD and gas support use these overrides when reading or writing M68K COFF objects for A/UX shared-library and identification sections.

## Risks
Because it globally redefines common `STYP_*` macros, accidental inclusion in non-A/UX code can change section interpretation. `STYP_OVER` becomes zero and `STYP_INFO` aliases `STYP_IDENT`, so generic logic must tolerate those collapsed meanings.

## Test/Build Signals
Signals include compiling the A/UX target backend, verifying `.lib` sections use 64-byte padded shared-library path semantics, and checking emitted section flags against A/UX expectations rather than generic M68K COFF values.
