# Research: sources/newlib-cygwin/libgloss/pru/Makefile.inc

## Purpose
Automake fragment that installs PRU startup objects and builds the PRU `libgloss.a` support library.

## Important APIs/Data Structures
Important build variables include none visible. Declared or implied targets include none visible. Source/build artifacts referenced here include `%D%/crt0.o`, `%D%/crt0-minrt.o`, `%D%/crt0.S`, `%D%/crt0-minrt.S`, `%D%/libgloss.a`, `%D%/do_global_dtors.c`, `%D%/gettimeofday.c`, `%D%/isatty.c`, `%D%/putnum.c`, `%D%/raise.c`, `%D%/inbyte.c`, `%D%/outbyte.c`, `%D%/sbrk.c`, `%D%/stat.c`.

## Control Flow
Configuration substitutes tool, path, and target variables first. The build then collects architecture support objects into one or more board or ABI libraries, installs startup/linker/spec files where applicable, and exposes test or clean/install targets through the enclosing libgloss build.

## Dependencies
Depends on PRU startup assembly, syscall veneer assembly, C helpers for heap/time/terminal behavior, and a simulator device-spec file.

## Integration Points
This file is pulled into the newlib/libgloss target build and decides which objects become startup files, `libgloss.a`-style archives, simulator libraries, or board packages for this architecture.

## Risks
The main risks are stale generated makefiles, missing board linker scripts, object lists that diverge from the actual source files, and target-specific flags that only fail when a cross compiler or simulator build exercises that branch.

## Test/Build Signals
Useful signals are successful archive creation with `ar`/`ranlib`, installation of expected startup/spec/linker artifacts, and any target test rule reaching linked executables, S-records, or disassemblies without missing-object diagnostics.
