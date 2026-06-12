# Research: sources/musl/include/stdnoreturn.h

## Purpose
Defines ISO C noreturn keyword compatibility macro. The file has 7 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Representative object-like macros/constants include `noreturn`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `features.h` for prerequisite types, constants, or architecture-specific layout. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
the header is intentionally small, so the main risk is breaking legacy include compatibility or changing the forwarded namespace.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/stdnoreturn.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on.
