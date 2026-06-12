# Research: sources/newlib-cygwin/libgloss/i960/Makefile.inc

## Purpose
Automake fragment for this target family, listing installed data, crt objects, libraries, and source membership. Intel i960 mon960 runtime support: crt0 registration, simulator/monitor syscall veneers, and simple libc glue.

## Important APIs/Data Structures
Build variables/fragments: `multilibtool_DATA += \`, `libobjs_a_SOURCES += \`, `multilibtool_LIBRARIES += %D%/libmon960.a`, `%C%_libmon960_a_SOURCES = \`. Targets/rules visible here: No explicit named symbols found; behavior is exposed through build inclusion or preprocessor expansion.

## Control Flow
Build flow is declarative: autoconf/automake substitutes tool variables, object and library lists select target sources, pattern rules compile C/assembly, and install/clean targets move or remove generated CRT, libraries, linker scripts, and headers.

## Dependencies
Depends on mon960 syscall numbers, `asm.h` entry macros, monitor `calls` conventions, and linker-provided heap end symbols. It also depends on the configured compiler, assembler, archiver, linker, ranlib, install program, and generated config/status files.

## Integration Points
Built by `i960/Makefile.inc` into `crt0.o`, `mon960.ld`, and `libmon960.a` for i960 monitor/simulator targets. Because it declares source membership, changes here can add/remove objects from installed runtime libraries.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly. Object-list or install-rule drift can break target runtime packaging without changing source behavior.

## Test/Build Signals
Signals come from successful configure substitution, target build of listed objects/libraries, `install` staging, and `clean/distclean` removing generated outputs. This file has no standalone unit test.
