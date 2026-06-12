# Research: sources/newlib-cygwin/winsup/cygwin/include/monetary.h

## Purpose
Declares locale-aware monetary formatting APIs `strfmon` and `strfmon_l`.

## Important APIs/Data Structures
Important declarations include functions `strfmon`, `strfmon_l`; structs none declared; typedefs none declared; and macros/constants none declared. The header role is public C/POSIX compatibility include, C/C++ linkage guarded declarations, function prototype provider.

## Control Flow
At compile time, the include path enters through the `_MONETARY_H_` guard; then imports `sys/cdefs.h`, `sys/types.h`, `sys/_locale.h` before exposing local declarations; conditional blocks gate declarations on `_MONETARY_H_`, `__POSIX_VISIBLE >= 200809`; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `sys/cdefs.h`, `sys/types.h`, `sys/_locale.h`.

## Integration Points
Integrates as a libc-facing declaration header: applications include it to compile against functions implemented elsewhere in the Cygwin/Newlib runtime.

## Risks
feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions.
