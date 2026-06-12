# Research: sources/newlib-cygwin/newlib/libc/machine/spu/vfiprintf.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/vfiprintf.c` includes `vfprintf.c` to provide the integer-only formatted-output alias from the same SPU forwarding body.

## Important APIs and Data Structures

- Primary public symbols or entry points: `vfiprintf`.
- Important macros: `INTEGER_ONLY`.
- Direct includes: `vfprintf.c`.
- The wrapper-specific argument struct pads pointer-sized fields to the PPE-facing ABI and stores a copied `va_list`.

## Control Flow

The file contains no independent control path; it includes `vfprintf.c`, so preprocessing compiles the same PPE-forwarding implementation under the integer-only entry-point name expected by newlib.

## Dependencies

The file depends on direct includes `vfprintf.c`.

## Integration Points

This file integrates SPU libc stdio with PPE-hosted C99 services, using fixed SPE stream handles and forwarding opcodes.

## Risks

The padded argument layouts and synthetic `va_list` frame must match the CBE ABI and PPE service expectations exactly.

## Test and Build Signals

Source size signal: 2 lines. SPU/PPE integration tests should compare return values and side effects with the corresponding hosted C stdio function.
