# Research: sources/newlib-cygwin/libgloss/m68k/mvme.S

## Purpose

Provides MVME monitor-backed exit and serial/debug I/O routines.

## Important APIs and Data Structures

Exports `_exit`, `outln`, `outbyte`, `putDebugChar`, `inbyte`, `getDebugChar`, `havebyte`, `exceptionHandler`, and a common `vbr_table`. Defines MVME monitor command constants after the routines.

## Control Flow

The routines issue `trap #15` with a monitor command word to return to the monitor, read/write characters, output strings, or poll input availability. `exceptionHandler` is declared for debugger-stub integration.

## Dependencies

Depends on `asm.h` and the MVME-135 monitor trap #15 command ABI.

## Integration Points

Can back classic MVME BSPs and the remote GDB stub's `getDebugChar`/`putDebugChar` callbacks.

## Risks

Trap services require the expected ROM monitor. The stubbed `exceptionHandler` body has inactive code, so real vector management comes from `mvme135-asm.S` when enabled.

## Test and Build Signals

Signals include monitor console I/O, `havebyte` polling, and `_exit` returning control through the MVME monitor.
