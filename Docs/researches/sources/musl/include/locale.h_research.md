# Research: sources/musl/include/locale.h

## Purpose
Declares locale categories, `locale_t`, locale creation/switching/freeing APIs, and locale-aware query functions. The file has 88 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `lconv`. Function declarations include `setlocale`, `duplocale`, `freelocale`, `newlocale`, `uselocale`. Representative object-like macros/constants include `NULL`, `LC_CTYPE`, `LC_NUMERIC`, `LC_TIME`, `LC_COLLATE`, `LC_MONETARY`, `LC_MESSAGES`, `LC_ALL`, `LC_ALL_MASK`. Function-like macros include `NULL`, `LC_GLOBAL_LOCALE`, `LC_CTYPE_MASK`, `LC_NUMERIC_MASK`, `LC_TIME_MASK`, `LC_COLLATE_MASK`, `LC_MONETARY_MASK`, `LC_MESSAGES_MASK`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `bits/alltypes.h`. `bits/alltypes.h` type requests: `locale_t`. Conditional surfaces depend on `_GNU_SOURCE`, `_BSD_SOURCE`, `_POSIX_SOURCE`, `_POSIX_C_SOURCE`, `_XOPEN_SOURCE`, `__cplusplus`.

## Integration Points
Depends on `features.h`, `bits/alltypes.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/locale.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
