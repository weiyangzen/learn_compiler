# Research: sources/musl/include/stddef.h

## Purpose
Defines core C object-size, pointer-difference, wide-character, null, and `offsetof` facilities. The file has 27 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Representative object-like macros/constants include `NULL`. Function-like macros include `NULL`, `offsetof`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `bits/alltypes.h`. `bits/alltypes.h` type requests: `ptrdiff_t`, `size_t`, `wchar_t`, `max_align_t`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `bits/alltypes.h` for prerequisite types, constants, or architecture-specific layout. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
the header is intentionally small, so the main risk is breaking legacy include compatibility or changing the forwarded namespace.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/stddef.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on.
