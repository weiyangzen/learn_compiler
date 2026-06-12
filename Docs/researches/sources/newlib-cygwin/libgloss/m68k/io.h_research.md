# Research: sources/newlib-cygwin/libgloss/m68k/io.h

## Purpose

Defines the hosted/unhosted I/O protocol contract for m68k semihosted syscalls.

## Important APIs and Data Structures

In hosted builds it defines `HOSTED_*` request codes, `gdb_parambuf_t`, `struct gdb_stat`, `struct gdb_timeval`, GDB open/mode/seek/errno constants, and conversion-helper prototypes. In unhosted builds it can emit `.gnu.warning` strings for referenced I/O functions through the `IO` macro.

## Control Flow

The header contributes declarations and compile-time behavior only. Hosted wrapper sources include it after defining `IO`; unhosted builds use the macro to generate linker-warning data.

## Dependencies

Depends on `HOSTED` being defined by the build and on `<stdint.h>`, POSIX type headers, and GDB remote protocol layouts.

## Integration Points

Included by every `io-*.c` file and by board-specific hosted trap implementations indirectly through shared request codes.

## Risks

The protocol assumes m68k big-endian representation for structured integer fields. A missing `HOSTED` definition changes preprocessing dramatically. Warning-section behavior depends on GNU linker support.

## Test and Build Signals

Signals include consistent request codes with `m68k-semi.txt`, successful compilation of hosted and unhosted variants, and linker warnings for unhosted I/O use.
