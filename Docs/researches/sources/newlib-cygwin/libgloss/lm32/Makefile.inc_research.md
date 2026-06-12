# Research: sources/newlib-cygwin/libgloss/lm32/Makefile.inc

## Purpose
Automake fragment for this target family, listing installed data, crt objects, libraries, and source membership. LatticeMico32 libgloss startup and syscall support for simulator-hosted or bare-metal LM32 programs.

## Important APIs/Data Structures
Build variables/fragments: `multilibtool_DATA += %D%/crt0.o %D%/sim.ld`, `multilibtool_LIBRARIES += %D%/libgloss.a`, `libobjs_a_SOURCES += %D%/crt0.S`, `%C%_libgloss_a_SOURCES = \`. Targets/rules visible here: No explicit named symbols found; behavior is exposed through build inclusion or preprocessor expansion.

## Control Flow
Build flow is declarative: autoconf/automake substitutes tool variables, object and library lists select target sources, pattern rules compile C/assembly, and install/clean targets move or remove generated CRT, libraries, linker scripts, and headers.

## Dependencies
Uses LM32 assembly conventions, `syscall.h`, linker-provided section symbols, and global `errno` updates from simulator return registers. It also depends on the configured compiler, assembler, archiver, linker, ranlib, install program, and generated config/status files.

## Integration Points
Built by `lm32/Makefile.inc` into `crt0.o`, `sim.ld`, and `libgloss.a`. Because it declares source membership, changes here can add/remove objects from installed runtime libraries.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly. Object-list or install-rule drift can break target runtime packaging without changing source behavior.

## Test/Build Signals
Signals come from successful configure substitution, target build of listed objects/libraries, `install` staging, and `clean/distclean` removing generated outputs. This file has no standalone unit test.
