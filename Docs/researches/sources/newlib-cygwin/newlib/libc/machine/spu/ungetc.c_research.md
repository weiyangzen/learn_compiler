# Research: sources/newlib-cygwin/newlib/libc/machine/spu/ungetc.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/ungetc.c` implements `ungetc` as an SPU wrapper that forwards the character and stream handle to the PPE C99 service.

## Important APIs and Data Structures

- Assembly or exported labels detected: `Author`.
- Direct includes: `_ansi.h`, `c99ppe.h`, `stdio.h`.

## Control Flow

`ungetc` packs the character and stream handle into a padded argument struct and forwards `SPE_C99_UNGETC` through the C99 PPE service.

## Dependencies

The file depends on direct includes `_ansi.h`, `c99ppe.h`, `stdio.h`; the SPU-to-PPE C99 service ABI from `c99ppe.h`.

## Integration Points

This file integrates SPU libc stdio with PPE-hosted C99 services, using fixed SPE stream handles and forwarding opcodes.

## Risks

The main risk is ABI drift between this machine-specific file and the surrounding newlib target configuration.

## Test and Build Signals

Source size signal: 63 lines. SPU/PPE integration tests should compare return values and side effects with the corresponding hosted C stdio function.
