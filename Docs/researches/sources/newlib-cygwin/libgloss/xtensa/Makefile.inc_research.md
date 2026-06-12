# Research: sources/newlib-cygwin/libgloss/xtensa/Makefile.inc

## Purpose

This automake fragment defines Xtensa libgloss startup files, board libraries, semihosting libraries, and ESP board-specific source selection.

## Important APIs/Data Structures

- Sets `AM_CPPFLAGS_%C% = -D_LIBGLOSS -I$(srcdir)/%D%/include`.
- Installs specs files, linker specs, and `crt0.o`.
- Builds `libgloss.a`, `libsys_qemu.a`, and `libsys_openocd.a` when an ESP board is configured.
- Adds ESP32 or ESP32S3 board sources and include paths under board conditionals.

## Control Flow

Automake expands conditional blocks according to configure probes. The default board library uses UART/syscall/sleep/window-vector sources; QEMU and OpenOCD libraries compile `syscalls.c` with different semihosting macros.

## Dependencies

It depends on `HAVE_XTENSA_BOARD_ESP`, `HAVE_XTENSA_BOARD_ESP32`, and `HAVE_XTENSA_BOARD_ESP32S3` conditionals from `acinclude.m4`.

## Integration Points

This file integrates all Xtensa sources in this work item into the correct archive/spec/linker deliverables.

## Risks

Wrong board detection leads to missing include paths or wrong UART addresses. Semihosting macro selection changes syscall number definitions.

## Test/Build Signals

Build signals are installed specs/linker files and archives with board-specific objects for the configured ESP target.
