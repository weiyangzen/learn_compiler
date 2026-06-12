# Research: sources/uclibc-ng/libpthread/nptl/events.c

## Purpose
Implements NPTL helper code for events.

## Important APIs/Data Structures
Important APIs/data include `__nptl_create_event`, `__nptl_death_event`. Additional referenced symbols include `__nptl_create_event`, `__nptl_death_event`.

## Control Flow
The implementation operates on current-thread descriptor state, TLS variables, cleanup frames, or small hook functions depending on the helper. Key calls/macros observed: mostly declarative preprocessor or documentation flow.

## Dependencies
Depends on NPTL private headers such as `pthreadP.h` or `tls.h`, thread descriptor layout, hidden-symbol machinery, and libc support code selected by the build.

## Integration Points
Integrated into NPTL cancellation, cleanup, errno/resolver, debugger event, or libc-helper paths as selected by `Makefile.in`.

## Risks
These helpers are small but ABI-sensitive: cancellation bits, cleanup frame layout, TLS variables, and hidden symbol definitions must match the rest of NPTL.

## Test/Build Signals
Build with NPTL per-file CFLAGS from `Makefile.in`; run focused tests for cancellation cleanup, errno/h_errno isolation, and debugger hook presence as appropriate.
