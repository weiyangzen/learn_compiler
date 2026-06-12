# Research: sources/newlib-cygwin/libgloss/visium/Makefile.inc

## Purpose

This automake fragment defines the Visium startup object and three libgloss library variants: serial, simulator-hosted, and debug-hosted.

## Important APIs/Data Structures

- Installs `%D%/crt0.o` from `crt0.S`.
- Defines `%C%_hosted_sources` for GDB/simulator file I/O support.
- Builds `%D%/libserial.a`, `%D%/libsim.a`, and `%D%/libdebug.a` with different syscall backends.

## Control Flow

Automake expands the fragment into source lists. `libserial.a` uses simple serial I/O stubs; `libsim.a` includes `sim-syscalls.c` with `TARGET_SIM`; `libdebug.a` includes `syscalls.c` for software-interrupt hosted I/O.

## Dependencies

It depends on shared libgloss sources such as `close.c`, `read.c`, `write.c`, and local Visium sources listed in this work item.

## Integration Points

This file is the build integration switchboard for choosing serial-only versus hosted Visium runtime behavior.

## Risks

The hosted source list omits `_exit.c` because `syscalls.c` supplies `_exit`; source-list drift could cause duplicate or missing symbols.

## Test/Build Signals

Build signals are three archives with distinct syscall members and `crt0.o` installed for multilib use.
