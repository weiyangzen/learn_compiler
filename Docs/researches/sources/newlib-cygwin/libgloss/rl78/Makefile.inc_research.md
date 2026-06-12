# Research: sources/newlib-cygwin/libgloss/rl78/Makefile.inc

## Purpose
Automake fragment for RL78 libgloss startup objects, linker scripts, and simulator support library.

## Important APIs/Data Structures
Important build variables include none visible. Declared or implied targets include none visible. Source/build artifacts referenced here include `%D%/rl78.ld`, `%D%/rl78-sim.ld`, `%D%/gcrt0.o`, `%D%/crt0.o`, `%D%/crtn.o`, `%D%/gcrt0.S`, `%D%/crt0.S`, `%D%/crtn.S`, `%D%/libsim.a`, `%D%/sbrk.c`, `%D%/exit.S`, `%D%/open.S`, `%D%/close.S`, `%D%/read.S`.

## Control Flow
Configuration substitutes tool, path, and target variables first. The build then collects architecture support objects into one or more board or ABI libraries, installs startup/linker/spec files where applicable, and exposes test or clean/install targets through the enclosing libgloss build.

## Dependencies
Depends on `crt0.S`, `gcrt0.S`, `crtn.S`, `rl78-sys.h`, `syscall.h`, C heap/write/profiling helpers, and the simulator syscall assembly veneers.

## Integration Points
This file is pulled into the newlib/libgloss target build and decides which objects become startup files, `libgloss.a`-style archives, simulator libraries, or board packages for this architecture.

## Risks
The main risks are stale generated makefiles, missing board linker scripts, object lists that diverge from the actual source files, and target-specific flags that only fail when a cross compiler or simulator build exercises that branch.

## Test/Build Signals
Useful signals are successful archive creation with `ar`/`ranlib`, installation of expected startup/spec/linker artifacts, and any target test rule reaching linked executables, S-records, or disassemblies without missing-object diagnostics.
