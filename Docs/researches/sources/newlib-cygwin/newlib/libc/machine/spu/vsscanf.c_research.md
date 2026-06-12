# Research: sources/newlib-cygwin/newlib/libc/machine/spu/vsscanf.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/vsscanf.c` implements SPU `vsscanf` by copying the caller's `va_list`, packaging source string pointer, format pointer, and copied `va_list`, and forwarding opcode `SPE_C99_VSSCANF` to the PPE C99 service.

## Important APIs and Data Structures

- Primary public symbols or entry points: `vsscanf`.
- Assembly or exported labels detected: `Author`.
- Direct includes: `_ansi.h`, `c99ppe.h`, `stdarg.h`, `stdio.h`.
- The wrapper-specific argument struct pads pointer-sized fields to the PPE-facing ABI and stores a copied `va_list`.

## Control Flow

`vsscanf` stores source string pointer, format pointer, and copied `va_list` into a padded argument struct, uses `va_copy` for the incoming `va_list`, and calls `__send_to_ppe(SPE_C99_SIGNALCODE, SPE_C99_VSSCANF, &args)` to execute formatting or scanning on the PPE side.

## Dependencies

The file depends on direct includes `_ansi.h`, `c99ppe.h`, `stdarg.h`, `stdio.h`; the SPU-to-PPE C99 service ABI from `c99ppe.h`.

## Integration Points

This file integrates SPU libc stdio with PPE-hosted C99 services, using fixed SPE stream handles and forwarding opcodes.

## Risks

The padded argument layouts and synthetic `va_list` frame must match the CBE ABI and PPE service expectations exactly.

## Test and Build Signals

Source size signal: 71 lines. SPU/PPE integration tests should compare return values and side effects with the corresponding hosted C stdio function.
