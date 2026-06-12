# Research: sources/musl/include/getopt.h

## Purpose
Declares option parsing globals and `getopt`/`getopt_long` interfaces. The file has 30 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `option`. Function declarations include `getopt`, `getopt_long`, `getopt_long_only`. Extern objects include `optreset`. Representative object-like macros/constants include `no_argument`, `required_argument`, `optional_argument`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Conditional surfaces depend on `__cplusplus`.

## Integration Points
Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/getopt.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
