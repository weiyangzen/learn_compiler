# Research: sources/newlib-cygwin/libgloss/m68hc11/Makefile.in

## Purpose
Autoconf makefile template for this target family, defining objects, scripts, install rules, and clean/build targets. Motorola 68HC11/68HC12 libgloss makefile logic for assembling board support objects and installing target scripts.

## Important APIs/Data Structures
Build variables/fragments: `DESTDIR =`, `srcdir = @srcdir@`, `objdir = .`, `srcroot = $(srcdir)/../..`, `objroot = $(objdir)/../..`, `VPATH = $(srcdir) $(srcdir)/..`, `prefix = @prefix@`, `exec_prefix = @exec_prefix@`, `host_alias = @host_alias@`, `target_alias = @target_alias@`. Targets/rules visible here: `all`, `${BSP}`, `syscalls.o`, `close.o`, `fstat.o`, `getpid.o`, `isatty.o`, `kill.o`, `lseek.o`, `open.o`, `print.o`, `putnum.o`.

## Control Flow
Build flow is declarative: autoconf/automake substitutes tool variables, object and library lists select target sources, pattern rules compile C/assembly, and install/clean targets move or remove generated CRT, libraries, linker scripts, and headers.

## Dependencies
Depends on autoconf substitutions, target compiler/binutils, shared libgloss syscall source files, and generated `syscall.h` cleanup behavior. It also depends on the configured compiler, assembler, archiver, linker, ranlib, install program, and generated config/status files.

## Integration Points
Acts as the build/install driver for the m68hc11 libgloss target, wiring shared stubs into the architecture-specific BSP. Because it declares source membership, changes here can add/remove objects from installed runtime libraries.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly. Object-list or install-rule drift can break target runtime packaging without changing source behavior.

## Test/Build Signals
Signals come from successful configure substitution, target build of listed objects/libraries, `install` staging, and `clean/distclean` removing generated outputs. This file has no standalone unit test.
