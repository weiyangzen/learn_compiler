# Research: sources/newlib-cygwin/newlib/libc/machine/spu/syscall.def

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/spu/syscall.def` declares the SPU C99 stdio forwarding table that maps service opcodes to public wrapper names and fixed argument counts.

## Important APIs and Data Structures

- This file has no C function bodies; its public surface is its declarations, macros, assembly labels, or build-list entries.

## Control Flow

This file is consumed by inclusion or by the build system; there is no standalone runtime control flow beyond macro expansion, declarations, or exported assembly entry points.

## Dependencies

The file depends on the SPU-to-PPE C99 service ABI from `c99ppe.h`.

## Integration Points

This file integrates SPU libc stdio with PPE-hosted C99 services, using fixed SPE stream handles and forwarding opcodes.

## Risks

The main risk is ABI drift between this machine-specific file and the surrounding newlib target configuration.

## Test and Build Signals

Source size signal: 38 lines. the relevant target configuration should compile this file and run ABI smoke tests for its exported surface.
