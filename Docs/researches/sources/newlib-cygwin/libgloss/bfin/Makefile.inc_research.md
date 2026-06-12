# Research: sources/newlib-cygwin/libgloss/bfin/Makefile.inc

## Purpose
This Automake include defines how the Blackfin libgloss libraries, startup objects, linker scripts, tests, and headers are built and installed.

## Important APIs/Data Structures
It defines `%C%_CPPFLAGS`, `libsim.a`, `libbfinbsp.a`, `check_PROGRAMS += %D%/sim-test`, startup data objects `crt0.o`, `basiccrt.o`, `basiccrts.o`, `basiccrt561*.o`, and many installed linker scripts. It also installs headers from `include/*.h` and `include/sys/*.h` when not building a multilib subdir.

## Control Flow
Automake variable expansion collects simulator sources (`clear_cache_range.c`, `syscalls.c`), board BSP sources (`clear_cache_range.c`, `_exit.c`), and assembly startup sources (`crt0.S`, `basiccrt.S`). Explicit pattern rules compile `basiccrt.S` multiple times with different `-mcpu` defaults and preprocessor defines for SDRAM, BF561 core B, and BF60x core 1 variants.

## Dependencies
It depends on the surrounding libgloss Automake variables such as `multilibtool_LIBRARIES`, `multilibtool_DATA`, `libobjs_a_SOURCES`, `AM_CPPFLAGS`, and `CPPASCOMPILE`. Source dependencies are the BFIN C/assembly files and linker scripts listed in this include.

## Integration Points
This file is the build-system entry for the BFIN subset. It connects startup objects and BSP libraries to multilib installation and exposes processor linker scripts to toolchain users.

## Risks
The conditional `-mcpu` logic is subtle and changes defaults based on whether `CFLAGS` already contains `mcpu=`. Several BF60x rules are present but commented out from installed data. Header installation uses wildcards, so adding/removing headers changes install surface.

## Test/Build Signals
Useful signals are successful `make all` for BFIN multilibs, generation of all listed startup objects, installation of linker scripts and headers, and `sim-test` inclusion in check programs.
