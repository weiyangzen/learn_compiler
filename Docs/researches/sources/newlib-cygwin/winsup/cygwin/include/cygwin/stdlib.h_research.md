# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/stdlib.h

## Purpose
Adds Cygwin and BSD/GNU-flavored stdlib declarations for program-name access, environment mutation, PTY helpers, path canonicalization, and malloc compatibility wrappers.

## Important APIs/Data Structures
Important declarations include functions `getprogname`, `setprogname`, `canonicalize_file_name`, `unsetenv`, `clearenv`, `ptsname`, `grantpt`, `unlockpt`, `ptsname_r`, `getpt`, `posix_openpt`, `memalign`, `valloc`, `getloadavg`; structs none declared; typedefs none declared; and macros/constants `unsetenv`. The header role is Cygwin-private public ABI include, C/C++ linkage guarded declarations, function prototype provider.

## Control Flow
At compile time, the include path enters through the `_CYGWIN_STDLIB_H` guard; then imports `sys/cdefs.h`, `cygwin/wait.h` before exposing local declarations; conditional blocks gate declarations on `_CYGWIN_STDLIB_H`, `__cplusplus`, `__GNU_VISIBLE`, `__BSD_VISIBLE || __POSIX_VISIBLE >= 200112`, `__MISC_VISIBLE`, and 5 more; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `sys/cdefs.h`, `cygwin/wait.h`; Cygwin runtime headers and Newlib type definitions.

## Integration Points
Integrates as a libc-facing declaration header: applications include it to compile against functions implemented elsewhere in the Cygwin/Newlib runtime.

## Risks
macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; preprocessor tests should confirm important constants remain available with expected values.
