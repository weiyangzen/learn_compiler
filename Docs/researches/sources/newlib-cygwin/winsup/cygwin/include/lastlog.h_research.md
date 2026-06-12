# Research: sources/newlib-cygwin/winsup/cygwin/include/lastlog.h

## Purpose
Defines the legacy `lastlog` record structure used by login accounting consumers.

## Important APIs/Data Structures
Important declarations include functions none declared; structs `lastlog`; typedefs none declared; and macros/constants none declared. The header role is public C/POSIX compatibility include, ABI data-layout provider.

## Control Flow
At compile time, the include path enters through the `_LASTLOG_H` guard; then imports `utmp.h` before exposing local declarations; conditional blocks gate declarations on `_LASTLOG_H`; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
direct includes: `utmp.h`.

## Integration Points
Integrates process, terminal, login-accounting, signal, debugger, and wait-status consumers with Cygwin's Unix-on-Windows ABI.

## Risks
structure and typedef changes can break ABI or binary compatibility; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures.
