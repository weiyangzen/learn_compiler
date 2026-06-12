# Research: sources/uclibc-ng/libc/Makefile.in

## Purpose
Defines libc aggregate build composition, linker flags, version-script handling, included subsystem makefiles, static/shared object aggregation, and libc shared-library generation rules.

## Important APIs/Data Structures
Important variables include `libc_DIR`, `libc_OUT`, `VERSION_SCRIPT`, `LDFLAGS-libc.so`, `LIBS-libc.so`, `libc_FULL_NAME`, `libc-a-y`, `libc-so-y`, `lib-a-y`, `lib-so-y`, `and included subsystem makefiles such as libc/inet/Makefile.in`.

## Control Flow
Make discovers an architecture version script, sets libc shared-library link flags and dependencies, includes subsystem object lists, converts objects to PIC variants when `DOPIC=y`, adds optional libraries according to feature toggles, and emits targets for archives/shared objects.

## Dependencies
Depends on global build variables, architecture sysdeps, many libc subsystem makefiles, optional library object lists, nonshared libraries, interpreter/ldso variables, and linker support for version scripts and init hooks.

## Integration Points
This is the aggregation point that pulls `libc/inet` objects into libc and also folds selected libdl/libm/libpthread/librt-style objects into static or shared libc outputs.

## Risks
Feature-condition mistakes can omit required objects or duplicate symbols. Version-script and output-format commands are linker-sensitive. PIC substitution must be consistent for static archives built under `DOPIC`.

## Test/Build Signals
A full libc build should produce `libuClibc-$(VERSION).so`, `libc.a`, and dependency artifacts. Configuration matrix builds are needed for optional library and PIC/shared combinations.
