# Research: sources/uclibc-ng/libc/string/aarch64/memcpy.S

## Purpose

`sources/uclibc-ng/libc/string/aarch64/memcpy.S` provides the AArch64 optimized `memcpy`/move-capable copy routine for libc string operations.

## Important APIs and Data Structures

Important APIs are exported assembler symbols and aliases for `memcpy. Register aliases`, `ENTRY`, `END`, and alias macros define the ABI boundary. Detected aliases: memcpy.

## Control Flow

The assembly divides copies into small, medium, and long cases, uses paired loads/stores for 16-byte chunks, aligns long copies to reduce cache-line crossings, and contains a backward-copy path for overlap-sensitive movement.

## Dependencies

Direct dependencies: `<sysdep.h>` Major configuration guards include no major preprocessor condition.

## Integration Points

It integrates with `libc/string/Makefile.in`, which can prefer `aarch64` assembly over generic C implementations when `UCLIBC_HAS_STRING_ARCH_OPT` is enabled.

## Risks

Risks include ABI register preservation mistakes, unaligned-access assumptions, endian-specific bugs, overlap handling differences between memcpy/memmove-like paths, and duplicate symbols when generic fallbacks are not filtered.

## Test and Build Signals

Signals are successful `aarch64` assembly builds, libc link tests for the exported symbol, and string/memory conformance tests covering zero length, small tails, unaligned addresses, overlap where applicable, and large buffers.
