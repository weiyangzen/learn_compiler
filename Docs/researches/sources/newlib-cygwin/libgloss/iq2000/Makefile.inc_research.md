# Research: sources/newlib-cygwin/libgloss/iq2000/Makefile.inc

## Purpose
Automake fragment for this target family, listing installed data, crt objects, libraries, and source membership. IQ2000 libgloss support, mostly thin C wrappers around the architecture syscall/trap interface plus startup and heap handling.

## Important APIs/Data Structures
Build variables/fragments: `multilibtool_DATA += %D%/crt0.o %D%/sim.ld`, `multilibtool_LIBRARIES += %D%/libeval.a`, `libobjs_a_SOURCES += %D%/crt0.S %D%/test.o`, `%C%_libeval_a_SOURCES = \`, `check_PROGRAMS += %D%/test`. Targets/rules visible here: No explicit named symbols found; behavior is exposed through build inclusion or preprocessor expansion.

## Control Flow
Build flow is declarative: autoconf/automake substitutes tool variables, object and library lists select target sources, pattern rules compile C/assembly, and install/clean targets move or remove generated CRT, libraries, linker scripts, and headers.

## Dependencies
Most files include `_ansi.h`, POSIX/newlib type headers, `trap.h`, and shared `syscall.h` numbers; `trap.c` supplies the inline assembly boundary. It also depends on the configured compiler, assembler, archiver, linker, ranlib, install program, and generated config/status files.

## Integration Points
Built by `iq2000/Makefile.inc` into `crt0.o`, `sim.ld`, and `libeval.a`, giving newlib system calls a simulator/evaluation-board backend. Because it declares source membership, changes here can add/remove objects from installed runtime libraries.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly. Object-list or install-rule drift can break target runtime packaging without changing source behavior. Heap pointers rely on linker symbols and have limited collision checking, so linker-script or memory-map changes are risky.

## Test/Build Signals
Signals come from successful configure substitution, target build of listed objects/libraries, `install` staging, and `clean/distclean` removing generated outputs. This file has no standalone unit test.
