# Research: sources/newlib-cygwin/newlib/libc/machine/spu/sscanf.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/sscanf.S` implements the SPU non-`va_list` `sscanf` entry point by constructing a CBE ABI varargs frame and forwarding the request to the PPE C99 service.

## Important APIs and Data Structures

- Primary public symbols or entry points: `sscanf`.
- Assembly or exported labels detected: `sscanf`.
- Direct includes: `c99ppe.h`.

## Control Flow

`sscanf` saves the caller link register, loads the fixed-argument count, calls `__stack_reg_va` to lay out fixed arguments and a `va_list`-style stack frame, forwards `SPE_C99_VSSCANF` through `__send_to_ppe`, then restores the adjusted stack and returns the PPE result.

## Dependencies

The file depends on direct includes `c99ppe.h`; the SPU-to-PPE C99 service ABI from `c99ppe.h`.

## Integration Points

This file integrates SPU libc stdio with PPE-hosted C99 services, using fixed SPE stream handles and forwarding opcodes.

## Risks

The padded argument layouts and synthetic `va_list` frame must match the CBE ABI and PPE service expectations exactly.

## Test and Build Signals

Source size signal: 51 lines. SPU/PPE integration tests should compare return values and side effects with the corresponding hosted C stdio function.
