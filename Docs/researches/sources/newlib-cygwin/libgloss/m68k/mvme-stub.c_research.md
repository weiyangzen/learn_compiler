# Research: sources/newlib-cygwin/libgloss/m68k/mvme-stub.c

## Purpose

Implements a legacy GDB remote serial debugging stub for m68k/MVME targets.

## Important APIs and Data Structures

Defines packet buffers, `registers`, `Frame`, `gdbFrameStack`, `remcomStack`, `getpacket`, `putpacket`, `mem2hex`, `hex2mem`, `computeSignal`, `handle_exception`, `set_debug_traps`, `breakpoint`, and `_returnFromException`. Uses external `getDebugChar`, `putDebugChar`, `_catchException`, and return helpers.

## Control Flow

The stub receives `$...#checksum` packets, acknowledges checksums, handles GDB commands for register read/write, memory read/write, continue, step, kill, and signal query, maps exception vectors to Unix-like signals, and returns from exceptions through assembly helpers.

## Dependencies

Depends on low-level serial routines, `setjmp`/`longjmp` for bus-error recovery, m68k exception frame conventions, and assembly support in `mvme135-asm.S`.

## Integration Points

Optionally included in MVME BSPs for remote debugging; `Makefile.in` comments show it is available but not default in the MVME object list.

## Risks

The code is legacy K&R style, target-hardware-only, and sensitive to exception frame formats. Buffer length is fixed, packet handling is minimal, and memory commands can fault.

## Test and Build Signals

Signals include `set_debug_traps()` installing vectors, `breakpoint()` entering remote protocol, GDB `g/G/m/M/c/s/?` commands working over the serial monitor link, and bus errors returning `E03`.
