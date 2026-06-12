# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/utmp.h

## Purpose
Defines legacy utmp sizing and record-type constants plus the Cygwin `WTMP_FILE` alias.

## Important APIs/Data Structures
Important declarations include functions none declared; structs none declared; typedefs none declared; and macros/constants `CYGWIN_UTMP_H`, `WTMP_FILE`, `UT_LINESIZE`, `UT_NAMESIZE`, `UT_HOSTSIZE`, `UT_IDLEN`, `RUN_LVL`, `BOOT_TIME`, `NEW_TIME`, `OLD_TIME`, `INIT_PROCESS`, `LOGIN_PROCESS`, `USER_PROCESS`, `DEAD_PROCESS`. The header role is Cygwin-private public ABI include, C/C++ linkage guarded declarations.

## Control Flow
At compile time, the include path enters through the `CYGWIN_UTMP_H` guard; then imports `sys/types.h`, `time.h`, `paths.h` before exposing local declarations; conditional blocks gate declarations on `CYGWIN_UTMP_H`, `__cplusplus`; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
direct includes: `sys/types.h`, `time.h`, `paths.h`; Cygwin runtime headers and Newlib type definitions.

## Integration Points
Integrates process, terminal, login-accounting, signal, debugger, and wait-status consumers with Cygwin's Unix-on-Windows ABI.

## Risks
macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; preprocessor tests should confirm important constants remain available with expected values.
