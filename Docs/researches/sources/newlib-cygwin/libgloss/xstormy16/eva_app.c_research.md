# Research: sources/newlib-cygwin/libgloss/xstormy16/eva_app.c

## Purpose

This file provides Xstormy16 application glue for programs running under the EVA GDB debugging stub.

## Important APIs/Data Structures

- Fixed stub calls: `STUB_WRITE` at `0x8084` and `STUB_READ` at `0x8088`.
- APIs: `print`, `_write`, `_read`, `_sbrk`, and `_exit`.
- Heap starts at `_end` and is limited by `HEAP_LIMIT` `0xffff`.

## Control Flow

`print` and `_write` pass buffers to the stub write entry. `_read` calls the stub read entry. `_sbrk` advances a static heap pointer if the request fits. `_exit` loops, executing a special breakpoint instruction to re-enter the stub.

## Dependencies

It depends on `glue.h`, the EVA stub jump table established by `crt0_stub.s`, and linker symbol `_end`.

## Integration Points

`Makefile.inc` includes this file in `libeva_app.a` for applications controlled by the GDB stub.

## Risks

The fixed call addresses must match the stub image. `_sbrk` does not set `errno` on failure, and `_exit` never returns to a monitor with a status value.

## Test/Build Signals

Runtime signals are working GDB console read/write, successful heap allocation up to `0xffff`, and breakpoint entry on exit.
