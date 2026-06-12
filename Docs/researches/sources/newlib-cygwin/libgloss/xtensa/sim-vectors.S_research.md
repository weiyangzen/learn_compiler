# Research: sources/newlib-cygwin/libgloss/xtensa/sim-vectors.S

## Purpose

This Xtensa simulator vector file provides basic exception vectors, an unhandled-exception panic path, and windowed alloca exception support.

## Important APIs/Data Structures

- Defines `_xt_unhandled_exc`, `_xt_alloca_exc`, `_xt_user_exc`, and vector symbols `NMIExceptionVector`, `KernelExceptionVector`, `_UserExceptionVector`, and `DoubleExceptionVector`.
- Uses `SYS_write` and `SYS_exit` through `simcall` for panic reporting when literals are available.
- Handles `EXCCAUSE_ALLOCA` by routing to the correct window underflow handler.

## Control Flow

Unhandled vectors jump to `_xt_unhandled_exc`, which optionally writes a panic message and exits. User exceptions preserve `a0`, inspect `EXCCAUSE`, handle alloca for windowed ABI, or fall back to panic.

## Dependencies

It depends on `xtensa/config/core-isa.h`, `syscalls.h`, and window underflow handlers from `window-vectors.S`.

## Integration Points

`Makefile.inc` includes this file in `libsys_qemu.a` with `sim-call.S` and semihosted `syscalls.c`.

## Risks

The handlers are minimal and terminate most exceptions. Windowed alloca handling must match Xtensa ABI and vector placement.

## Test/Build Signals

Runtime tests should trigger an unhandled exception and observe panic/exit, and exercise alloca under windowed ABI if supported.
