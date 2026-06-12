# Research: sources/uclibc-ng/libc/string/arm/bcopy.S

## Purpose

`sources/uclibc-ng/libc/string/arm/bcopy.S` provides an ARM architecture-specific string/memory helper used by libc.

## Important APIs and Data Structures

Important APIs are exported assembler symbols and aliases for `bcopy. Register aliases`, `ENTRY`, `END`, and alias macros define the ABI boundary. Detected aliases: none.

## Control Flow

The assembly selects ARM/Thumb paths with preprocessor guards, handles alignment and overlap where relevant, and dispatches to word-copy loops plus byte tails.

## Dependencies

Direct dependencies: `<features.h>`, `<bits/arm_asm.h> Major configuration guards include __UCLIBC_SUSV3_LEGACY__`, `defined(__thumb__) && !defined(__thumb2__)`.

## Integration Points

It integrates with `libc/string/Makefile.in`, which can prefer `arm` assembly over generic C implementations when `UCLIBC_HAS_STRING_ARCH_OPT` is enabled.

## Risks

Risks include ABI register preservation mistakes, unaligned-access assumptions, endian-specific bugs, overlap handling differences between memcpy/memmove-like paths, and duplicate symbols when generic fallbacks are not filtered.

## Test and Build Signals

Signals are successful `arm` assembly builds, libc link tests for the exported symbol, and string/memory conformance tests covering zero length, small tails, unaligned addresses, overlap where applicable, and large buffers.
