# Research: sources/newlib-cygwin/libgloss/i386/Makefile.inc

## Purpose
Automake fragment for this target family, listing installed data, crt objects, libraries, and source membership. i386 Cygmon runtime support: startup, syscall macros, monitor-backed C library shims, and gprof-style profiling support.

## Important APIs/Data Structures
Build variables/fragments: `multilibtool_DATA += \`, `multilibtool_DATA += %D%/cygmon-crt0.o`, `libobjs_a_SOURCES += %D%/cygmon-crt0.S`, `multilibtool_LIBRARIES += %D%/libcygmon.a`, `%C%_libcygmon_a_SOURCES = \`, `%C%_libcygmon_a_CPPFLAGS = \`. Targets/rules visible here: No explicit named symbols found; behavior is exposed through build inclusion or preprocessor expansion.

## Control Flow
Build flow is declarative: autoconf/automake substitutes tool variables, object and library lists select target sources, pattern rules compile C/assembly, and install/clean targets move or remove generated CRT, libraries, linker scripts, and headers.

## Dependencies
Depends on x86 inline assembly, Cygmon syscall numbers, `cygmon-syscall.h`, and standard newlib headers for errno, file status, time, and profiling data. It also depends on the configured compiler, assembler, archiver, linker, ranlib, install program, and generated config/status files.

## Integration Points
Built by `i386/Makefile.inc` into `cygmon-crt0.o`, `libcygmon.a`, and installed linker script data for Cygmon-hosted programs. Because it declares source membership, changes here can add/remove objects from installed runtime libraries.

## Risks
Object-list or install-rule drift can break target runtime packaging without changing source behavior.

## Test/Build Signals
Signals come from successful configure substitution, target build of listed objects/libraries, `install` staging, and `clean/distclean` removing generated outputs. This file has no standalone unit test.
