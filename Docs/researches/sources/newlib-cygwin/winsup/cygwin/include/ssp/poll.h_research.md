# Research: sources/newlib-cygwin/winsup/cygwin/include/ssp/poll.h

## Purpose
Defines stack-smashing-protection fortify wrappers for `poll` and `ppoll` buffer-size validation.

## Important APIs/Data Structures
Important declarations include functions none declared; structs none declared; typedefs none declared; and macros/constants none declared. The header role is public C/POSIX compatibility include, C/C++ linkage guarded declarations.

## Control Flow
At compile time, the include path enters through the `_SSP_POLL_H_` guard; then imports `ssp/ssp.h` before exposing local declarations; conditional blocks gate declarations on `_SSP_POLL_H_`, `__SSP_FORTIFY_LEVEL > 0`, `__GNU_VISIBLE`; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
direct includes: `ssp/ssp.h`.

## Integration Points
Integrates at compile time by supplying constants, typedefs, and layout definitions consumed by adjacent public headers and application source.

## Risks
feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present.
