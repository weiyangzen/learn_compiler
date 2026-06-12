# Research: sources/make/mk/VMS.mk

## Purpose
Supplies VMS-specific overrides for GNU Make's non-Automake `Basic.mk` build path.

## Important APIs/data structures
Defines VMS path variables, object/executable suffixes, compiler defines, include and prefix flags, `LDLIBS`, platform source additions, built headers, command templates `COMPILE.cmd`, `LINK.cmd`, `MKDIR.cmd`, `RM.cmd`, `CP.cmd`, `CLEANSPACE`, and a rule copying `src/config.h-vms`.

## Control flow
Make conditionals distinguish DEC C (`cc`) from GCC and VAX from other architectures.  Recipes use VMS command syntax and add VMS, glob, and optional alloca sources to the program build.

## Dependencies
Depends on `Basic.mk`, VMS compilers/linkers, VMS C runtime conventions, `src/config.h-vms`, and the listed platform sources.

## Integration points
Enables building GNU Make on VMS outside the normal POSIX autotools flow.

## Risks
VMS command syntax and compiler options are brittle and environment-specific.  Symbol prefix exclusions for `glob`/`globfree` must stay aligned with the vendored glob implementation.

## Test/build signals
A VMS Basic.mk build should compile added VMS/glob sources, copy the VMS config header, link the executable, and either skip or separately handle tests because `CHECK.cmd` is empty.
