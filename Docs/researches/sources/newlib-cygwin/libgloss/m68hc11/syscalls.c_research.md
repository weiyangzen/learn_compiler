# Research: sources/newlib-cygwin/libgloss/m68hc11/syscalls.c

## Purpose

Provides minimal newlib syscall hooks for M68HC11/M68HC12 programs: serial-backed `read`/`write` and a simple heap-growth `sbrk`.

## Important APIs and Data Structures

Exports `read(int, void *, size_t)`, `write(int, const void *, size_t)`, and `sbrk(ptrdiff_t)`. Uses external `outbyte(char)`, `inbyte(void)`, linker symbol `_end`, and the current stack pointer register.

## Control Flow

`read` fills the caller buffer one byte at a time until the requested count or a newline/carriage return. `write` emits every byte through `outbyte`. `sbrk` initializes the heap at `_end`, checks the requested growth against `sp`, reports a heap/stack collision, and calls `abort` on overflow.

## Dependencies

Depends on the serial routines in `sci-inout.S`, the linker defining `_end`, and libc symbols such as `abort`. It includes standard newlib headers for types but ignores the file descriptor argument.

## Integration Points

Newlib malloc and stdio ultimately rely on these hooks in small M68HC11/M68HC12 bare-metal configurations. The file ties C library I/O to the SCI implementation.

## Risks

File descriptors are not validated or multiplexed, so all reads/writes use one serial device. `sbrk` aborts instead of returning `ENOMEM` on collision, and stack comparison assumes a conventional upward heap/downward stack layout.

## Test and Build Signals

Test/build signals include resolving `_sbrk`/`read`/`write`, malloc succeeding until the stack guard is reached, and serial echo or line input working through libc calls.
