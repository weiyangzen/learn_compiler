# Research: sources/musl/include/stdio_ext.h

## Purpose
Declares GNU stdio extension queries and stream-control helpers. The file has 34 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Function declarations include `_flushlbf`, `__fsetlocking`, `__fwriting`, `__freading`, `__freadable`, `__fwritable`, `__flbf`, `__fbufsize`, `__fpending`, `__fpurge`, `__freadahead`, `__freadptr`, `__freadptrinc`, `__fseterr`. Representative object-like macros/constants include `FSETLOCKING_QUERY`, `FSETLOCKING_INTERNAL`, `FSETLOCKING_BYCALLER`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `stdio.h`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `stdio.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/stdio_ext.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
