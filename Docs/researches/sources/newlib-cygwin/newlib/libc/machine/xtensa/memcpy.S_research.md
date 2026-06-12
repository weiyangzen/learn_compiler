# Research: sources/newlib-cygwin/newlib/libc/machine/xtensa/memcpy.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/xtensa/memcpy.S` implements the Xtensa assembly `memcpy` routine with Xtensa ABI and instruction-set assumptions.

## Important APIs and Data Structures

- Primary public symbols or entry points: `memcpy`.
- Assembly or exported labels detected: `.Lbytecopy`, `.Ldone`, `.Ldst1mod2`, `.Ldst2mod4`, `.Ldstaligned`, `.Lsrcunaligned`, `__memcpy_aux`, `memcpy`.
- Important macros: `UNALIGNED_ADDRESSES_CHECKED`.
- Direct includes: `xtensa-asm.h`.

## Control Flow

The Xtensa routine enters through the global `memcpy` label, handles alignment and short lengths explicitly, uses Xtensa load/store/branch idioms for the hot loop, and returns through the target ABI's leaf-return sequence.

## Dependencies

The file depends on direct includes `xtensa-asm.h`; Xtensa ABI, optional register windows, and `xtensa-asm.h` assembler helpers.

## Integration Points

This file contributes to the Xtensa machine libc support and is consumed by the machine build or assembly sources.

## Risks

Xtensa variants depend on ABI configuration macros; register-window and call0 paths must not be mixed incorrectly.

## Test and Build Signals

Source size signal: 343 lines. Xtensa builds should assemble under windowed/call0-relevant configurations and run string/memory ABI tests.
