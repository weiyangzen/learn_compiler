# Research: sources/newlib-cygwin/libgloss/hp74x/Makefile.in

## Purpose
Autoconf makefile template for this target family, defining objects, scripts, install rules, and clean/build targets. HP PA-RISC HP 9000/74x libgloss board-support and monitor-debugger code for booting, console I/O, exception vectors, and GDB remote-stub behavior.

## Important APIs/Data Structures
Build variables/fragments: `DESTDIR =`, `VPATH = @srcdir@`, `srcdir = @srcdir@`, `objdir = .`, `srcroot = $(srcdir)/../..`, `objroot = $(objdir)/../..`, `prefix = @prefix`, `exec_prefix = @exec_prefix@`, `bindir = @bindir@`, `libdir = @libdir@`. Targets/rules visible here: `all`, `test`, `$(STUBLIB)`, `checksum`, `hpstub`, `install`, `.c.o`, `.c.s`, `.s.o`, `.SUFFIXES`, `boot`, `.S.o`.

## Control Flow
Build flow is declarative: autoconf/automake substitutes tool variables, object and library lists select target sources, pattern rules compile C/assembly, and install/clean targets move or remove generated CRT, libraries, linker scripts, and headers.

## Dependencies
Local HP PA-RISC monitor contracts dominate: PDC/IODC calls, `hppa-defs.h`, IVA/vector setup, linker symbols, and HP tool commands in the makefile. It also depends on the configured compiler, assembler, archiver, linker, ranlib, install program, and generated config/status files.

## Integration Points
Integrated by the hp74x makefile into `crt0.o`, `hppa.o`, boot/test images, and the remote debugger path used by PA-RISC target firmware. Because it declares source membership, changes here can add/remove objects from installed runtime libraries.

## Risks
Object-list or install-rule drift can break target runtime packaging without changing source behavior.

## Test/Build Signals
Signals come from successful configure substitution, target build of listed objects/libraries, `install` staging, and `clean/distclean` removing generated outputs. This file has no standalone unit test.
