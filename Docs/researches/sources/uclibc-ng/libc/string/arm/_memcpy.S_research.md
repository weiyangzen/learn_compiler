# Research: sources/uclibc-ng/libc/string/arm/_memcpy.S

## Purpose

`sources/uclibc-ng/libc/string/arm/_memcpy.S` provides an ARM architecture-specific string/memory helper used by libc.

## Important APIs and Data Structures

Important APIs are exported assembler symbols and aliases for `memcpy. Register aliases`, `ENTRY`, `END`, and alias macros define the ABI boundary. Detected aliases: none.

## Control Flow

The assembly selects ARM/Thumb paths with preprocessor guards, handles alignment and overlap where relevant, and dispatches to word-copy loops plus byte tails.

## Dependencies

Direct dependencies: `<features.h>`, `<endian.h>`, `<bits/arm_asm.h>`, `<bits/arm_bx.h> Major configuration guards include !defined(THUMB1_ONLY)`, `defined(__thumb2__)`, `defined(__ARM_ARCH_4T__)`, `__BYTE_ORDER == __BIG_ENDIAN`, `__thumb2__`.

## Integration Points

It integrates with `libc/string/Makefile.in`, which can prefer `arm` assembly over generic C implementations when `UCLIBC_HAS_STRING_ARCH_OPT` is enabled.

## Risks

Risks include ABI register preservation mistakes, unaligned-access assumptions, endian-specific bugs, overlap handling differences between memcpy/memmove-like paths, and duplicate symbols when generic fallbacks are not filtered.

## Test and Build Signals

Signals are successful `arm` assembly builds, libc link tests for the exported symbol, and string/memory conformance tests covering zero length, small tails, unaligned addresses, overlap where applicable, and large buffers.
