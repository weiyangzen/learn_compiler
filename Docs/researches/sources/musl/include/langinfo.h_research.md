# Research: sources/musl/include/langinfo.h

## Purpose
Declares locale information item identifiers and `nl_langinfo` lookup APIs. The file has 98 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Function declarations include `nl_langinfo`, `nl_langinfo_l`. Representative object-like macros/constants include `ABDAY_1`, `ABDAY_2`, `ABDAY_3`, `ABDAY_4`, `ABDAY_5`, `ABDAY_6`, `ABDAY_7`, `DAY_1`, `DAY_2`, `DAY_3`, `DAY_4`, `DAY_5`, `DAY_6`, `DAY_7`, `ABMON_1`, `ABMON_2`, `ABMON_3`, `ABMON_4`, `ABMON_5`, `ABMON_6`, plus 8 more. Function-like macros include `NL_LOCALE_NAME`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `nl_types.h`, `bits/alltypes.h`. `bits/alltypes.h` type requests: `locale_t`. Conditional surfaces depend on `_GNU_SOURCE`, `_BSD_SOURCE`, `__cplusplus`.

## Integration Points
Depends on `features.h`, `nl_types.h`, `bits/alltypes.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility; function-like macros may evaluate arguments in ways callers rely on.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/langinfo.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
