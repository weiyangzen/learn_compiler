# Research: sources/newlib-cygwin/libgloss/xtensa/window-vectors.S

## Purpose

This file implements Xtensa windowed ABI register overflow and underflow vectors for 4-, 8-, and 12-register call windows.

## Important APIs/Data Structures

- Exports `_WindowOverflow4`, `_WindowUnderflow4`, `_WindowOverflow8`, `_WindowUnderflow8`, `_WindowOverflow12`, and `_WindowUnderflow12`.
- Places handlers in `.WindowVectors.text` at fixed offsets with `.org`.
- Uses `s32e`, `l32e`, `rfwo`, and `rfwu` to spill/fill window registers.

## Control Flow

Overflow handlers save the active caller window registers into the next stack frame and return from window overflow. Underflow handlers restore the required registers from stack frames and return from window underflow.

## Dependencies

It depends on Xtensa XEA/windowed-call ABI conventions and stack-frame layout.

## Integration Points

`sim-vectors.S` can branch to underflow handlers for alloca exceptions, and `Makefile.inc` includes this file in board `libgloss.a`.

## Risks

Offsets and save/restore registers are ABI-critical. Any section placement change can violate vector address requirements.

## Test/Build Signals

Runtime validation requires executing nested calls and returns deep enough to trigger overflow/underflow, plus alloca paths where applicable.
