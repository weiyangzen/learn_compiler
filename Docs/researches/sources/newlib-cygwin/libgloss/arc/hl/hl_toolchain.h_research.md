# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_toolchain.h

## Purpose

`hl_toolchain.h` defines toolchain attributes used by the ARC hostlink implementation.

## Important APIs and Data Structures

Important macros are `__uncached`, `__packed`, `__aligned`, `__noinline`, `__noreturn`, `__longcall`, `HL_MAX_DCACHE_LINE`, and `ALIGN(x,y)`. Definitions vary for MetaWare and GCC and include ARC64-specific adjustments.

## Control Flow

The header normalizes attributes so gateway structures can be uncached, packed, and aligned, and so functions can express noinline, noreturn, and long-call requirements portably.

## Dependencies

It depends on compiler predefined macros such as `__CCAC__`, `__GNUC__`, and `__ARC64__`.

## Integration Points

This header is included by all hostlink API and gateway files.

## Risks

Incorrect attribute mapping can break host-visible memory layout or cache coherency. `ALIGN` assumes power-of-two alignment values.

## Test and Build Signals

Build signals are warning-free attribute expansion under GCC and MetaWare. Runtime signals include hostlink buffers visible with the expected alignment and packing.
