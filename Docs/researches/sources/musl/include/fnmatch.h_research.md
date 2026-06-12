# Research: sources/musl/include/fnmatch.h

## Purpose
Declares shell-pattern matching with POSIX and GNU/BSD flag extensions. The file has 24 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Function declarations include `fnmatch`. Representative object-like macros/constants include `FNM_PATHNAME`, `FNM_NOESCAPE`, `FNM_PERIOD`, `FNM_LEADING_DIR`, `FNM_CASEFOLD`, `FNM_FILE_NAME`, `FNM_NOMATCH`. Function-like macros include `FNM_NOSYS`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Conditional surfaces depend on `__cplusplus`.

## Integration Points
Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/fnmatch.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
