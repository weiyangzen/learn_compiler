# Research: sources/newlib-cygwin/libgloss/m32r/Makefile.inc

## Purpose
Automake fragment for this target family, listing installed data, crt objects, libraries, and source membership. M32R libgloss support for simulator, Mon2000, UART/debug output, trap syscalls, and an embedded GDB remote stub.

## Important APIs/Data Structures
Build variables/fragments: `multilibtool_DATA += \`, `multilibtool_DATA += %D%/crt0.o`, `libobjs_a_SOURCES += %D%/crt0.S`, `%C%_common_lib_sources = \`, `multilibtool_LIBRARIES += %D%/libgloss.a`, `%C%_libgloss_a_SOURCES = \`, `multilibtool_LIBRARIES += %D%/libmon.a`, `%C%_libmon_a_SOURCES = \`, `libobjs_a_SOURCES += \`. Targets/rules visible here: No explicit named symbols found; behavior is exposed through build inclusion or preprocessor expansion.

## Control Flow
Build flow is declarative: autoconf/automake substitutes tool variables, object and library lists select target sources, pattern rules compile C/assembly, and install/clean targets move or remove generated CRT, libraries, linker scripts, and headers.

## Dependencies
Uses `syscall.h`, `eit.h`, trap assembly, Mon2000 trap #15 conventions, UART-mapped addresses, and GDB remote protocol helpers. It also depends on the configured compiler, assembler, archiver, linker, ranlib, install program, and generated config/status files.

## Integration Points
Built by `m32r/Makefile.inc` into `crt0.o`, `libgloss.a`, `libmon.a`, monitor specs/scripts, and standalone debug objects. Because it declares source membership, changes here can add/remove objects from installed runtime libraries.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly. Object-list or install-rule drift can break target runtime packaging without changing source behavior. Heap pointers rely on linker symbols and have limited collision checking, so linker-script or memory-map changes are risky.

## Test/Build Signals
Signals come from successful configure substitution, target build of listed objects/libraries, `install` staging, and `clean/distclean` removing generated outputs. This file has no standalone unit test.
