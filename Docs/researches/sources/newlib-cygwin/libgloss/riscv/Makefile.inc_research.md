# Research: sources/newlib-cygwin/libgloss/riscv/Makefile.inc

## Purpose
Automake fragment that builds RISC-V libgloss variants for normal proxy-kernel/syscall use, simulator specs, and semihosting.

## Important APIs/Data Structures
Important build variables include none visible. Declared or implied targets include none visible. Source/build artifacts referenced here include `%D%/nano.specs`, `%D%/sim.specs`, `%D%/semihost.specs`, `%D%/crt0.o`, `%D%/libgloss.a`, `%D%/sys_access.c`, `%D%/sys_chdir.c`, `%D%/sys_chmod.c`, `%D%/sys_chown.c`, `%D%/sys_close.c`, `%D%/sys_conv_stat.c`, `%D%/sys_execve.c`, `%D%/sys_exit.c`, `%D%/sys_faccessat.c`.

## Control Flow
Configuration substitutes tool, path, and target variables first. The build then collects architecture support objects into one or more board or ABI libraries, installs startup/linker/spec files where applicable, and exposes test or clean/install targets through the enclosing libgloss build.

## Dependencies
Depends on `crt0.o`, installed specs files, the generic `sys_*.c` syscall wrappers, semihosting replacements, and exported `machine/syscall.h`.

## Integration Points
This file is pulled into the newlib/libgloss target build and decides which objects become startup files, `libgloss.a`-style archives, simulator libraries, or board packages for this architecture.

## Risks
The main risks are stale generated makefiles, missing board linker scripts, object lists that diverge from the actual source files, and target-specific flags that only fail when a cross compiler or simulator build exercises that branch.

## Test/Build Signals
Useful signals are successful archive creation with `ar`/`ranlib`, installation of expected startup/spec/linker artifacts, and any target test rule reaching linked executables, S-records, or disassemblies without missing-object diagnostics.
