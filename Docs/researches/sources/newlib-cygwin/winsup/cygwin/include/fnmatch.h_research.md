# Research: sources/newlib-cygwin/winsup/cygwin/include/fnmatch.h

## Purpose
Declares pathname pattern matching flags and the `fnmatch` API.

## Important APIs/Data Structures
Important declarations include functions `fnmatch`; structs none declared; typedefs none declared; and macros/constants `FNM_NOMATCH`, `FNM_NOSYS`, `FNM_NOESCAPE`, `FNM_PATHNAME`, `FNM_PERIOD`, `FNM_LEADING_DIR`, `FNM_CASEFOLD`, `FNM_IGNORECASE`, `FNM_FILE_NAME`. The header role is public C/POSIX compatibility include, C/C++ linkage guarded declarations, function prototype provider.

## Control Flow
At compile time, the include path enters through the `_FNMATCH_H_` guard; then imports `sys/cdefs.h` before exposing local declarations; conditional blocks gate declarations on `_FNMATCH_H_`, `__GNU_VISIBLE`; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `sys/cdefs.h`.

## Integration Points
Integrates as a libc-facing declaration header: applications include it to compile against functions implemented elsewhere in the Cygwin/Newlib runtime.

## Risks
macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; preprocessor tests should confirm important constants remain available with expected values.
