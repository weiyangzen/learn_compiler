# Research: sources/musl/include/limits.h

## Purpose
Defines ISO C, POSIX, and XSI numeric/path/resource limits and pulls in architecture-specific limit values. The file has 166 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Representative object-like macros/constants include `CHAR_MIN`, `CHAR_MAX`, `CHAR_BIT`, `SCHAR_MAX`, `UCHAR_MAX`, `SHRT_MAX`, `USHRT_MAX`, `INT_MAX`, `UINT_MAX`, `LONG_MAX`, `LLONG_MAX`, `MB_LEN_MAX`, `PIPE_BUF`, `FILESIZEBITS`, `NAME_MAX`, `PATH_MAX`, `NGROUPS_MAX`, `ARG_MAX`, `IOV_MAX`, `SYMLOOP_MAX`, plus 6 more. Function-like macros include `CHAR_MIN`, `SCHAR_MIN`, `SHRT_MIN`, `INT_MIN`, `LONG_MIN`, `ULONG_MAX`, `LLONG_MIN`, `ULLONG_MAX`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `bits/alltypes.h`, `bits/limits.h`. Conditional surfaces depend on `_GNU_SOURCE`, `_BSD_SOURCE`, `_POSIX_SOURCE`, `_POSIX_C_SOURCE`, `_XOPEN_SOURCE`.

## Integration Points
Depends on `features.h`, `bits/alltypes.h`, `bits/limits.h` for prerequisite types, constants, or architecture-specific layout. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/limits.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on.
