# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_argc.c

## Purpose

`hl_argc.c` implements hostlink-backed argument count retrieval for ARC programs.

## Important APIs and Data Structures

Important APIs are `_hl_argc(void)` and public `_argc(void)`. `_hl_argc` sends `HL_SYSCALL_ARGC` with return format `:i` and initializes the count to zero.

## Control Flow

`_argc` delegates to `_hl_argc`. The hostlink message receives a 32-bit count when the host supports argument transfer; otherwise the default zero remains or the message failure returns zero-like behavior through the initialized variable.

## Dependencies

It depends on `hl_toolchain.h` and `hl_api.h`.

## Integration Points

This file feeds `arc-main-helper.c`, which allocates argv based on `_argc()`.

## Risks

A bogus large count from the host can drive excessive stack allocation later. Failure handling is intentionally minimal.

## Test and Build Signals

Build signals are inclusion in `libhl.a`. Runtime signals include `main` receiving the expected argc through the startup helper.
