# Research: sources/newlib-cygwin/libgloss/xstormy16/crt0.s

## Purpose

This is the Xstormy16 normal startup and interrupt-vector file for applications.

## Important APIs/Data Structures

- Exports `_start` in `.int_vec` with reset and interrupt jumps.
- Reset handler `_int_reset` sets `sp`, clears BSS, copies initialized data from ROM, calls `_hwinit`, `_init`, registers `_fini` with `atexit`, calls `main`, then `exit`.
- Provides weak interrupt handlers and weak `_hwinit`.

## Control Flow

Execution starts from the reset vector, performs memory setup, initializes hardware/runtime hooks, calls `main(0,0,0)`, and halts if `exit` returns. Default interrupt handlers simply `iret`.

## Dependencies

It depends on linker symbols `__stack`, `_edata`, `_end`, `__data`, and `__rdata`, plus C runtime symbols `_init`, `_fini`, `atexit`, `main`, and `exit`.

## Integration Points

`Makefile.inc` builds this into `crt0.o` for Xstormy16 multilib startup.

## Risks

ROM-to-RAM data copying assumes the linker layout and handles ROM above 64 KiB. Incorrect section symbols can corrupt memory. Weak interrupt handlers hide missing real handlers.

## Test/Build Signals

Build signals are successful assembly/linking with startup objects. Runtime checks should verify BSS clear, data copy, constructor/destructor hooks, and main exit propagation.
