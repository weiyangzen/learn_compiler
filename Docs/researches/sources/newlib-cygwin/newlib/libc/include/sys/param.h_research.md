# Research: sources/newlib-cygwin/newlib/libc/include/sys/param.h

## Purpose
This BSD compatibility header collects machine and system parameter constants. In this generic Newlib version it mainly forwards limits/endian/machine parameters and defines common utility macros.

## Important APIs/Data Structures
Important macros include `MAXPATHLEN` as `PATH_MAX`, `MAX(a,b)`, `MIN(a,b)`, and `howmany(x,y)`. There are no data structures or functions.

## Control Flow
The header has only include-time control: it includes configuration, system limits, machine endian, and machine parameters, then defines fallback utility macros.

## Dependencies
It depends on `sys/config.h`, `sys/syslimits.h`, `machine/endian.h`, and `machine/param.h` for target-specific values.

## Integration Points
BSD-derived code often includes `sys/param.h` for `MAXPATHLEN`, byte-order definitions, and alignment/counting helpers. This header acts as a compatibility aggregation point.

## Risks
`MAX` and `MIN` evaluate arguments more than once, so side effects in macro arguments are dangerous. `howmany` assumes arithmetic without overflow. `MAXPATHLEN` tracks the generic `PATH_MAX` unless a target overrides limits elsewhere.

## Test/Build Signals
Compile tests should include `sys/param.h` on each target and verify expected machine parameter overrides. Static-analysis or unit tests can catch accidental side-effect use of `MAX`, `MIN`, and `howmany`.
