# Research: sources/newlib-cygwin/libgloss/or1k/Makefile.inc

## Purpose
Defines the Automake fragment for building OR1K crt0, public headers, core support library, and board libraries.

## Important APIs/Data Structures
Adds `crt0.o`, installs `or1k-asm.h`, `or1k-nop.h`, `or1k-sprs.h`, and `or1k-support.h`, builds `libor1k.a`, and declares board archives such as `libboard-atlys.a`, `libboard-or1ksim.a`, and `libboard-ordb2a.a`.

## Control Flow
During build-system evaluation, the fragment appends OR1K sources to multilib tool targets and maps each board archive to one board source file.

## Dependencies
Depends on the surrounding libgloss Automake variables `%D%`, `%C%`, `multilibtool_*`, `libobjs_a_SOURCES`, and `includetool_DATA`.

## Integration Points
Integrates all OR1K runtime sources in this work item into the libgloss build and exposes board-specific archives chosen at link time.

## Risks
The source list names `%D%/outbyte.c` while this work item includes `outbyte.S`; if the repository does not generate or alias `outbyte.c`, the build can miss the assembly implementation. Adding a board source also requires updating this fragment.

## Test/Build Signals
Build signal is generated Makefile content containing `libor1k.a`, `crt0.o`, installed headers, and all board archives. A target build should confirm each archive has the expected object.
