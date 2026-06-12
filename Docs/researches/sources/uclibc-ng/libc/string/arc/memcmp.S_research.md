# Research: sources/uclibc-ng/libc/string/arc/memcmp.S

## Purpose

`sources/uclibc-ng/libc/string/arc/memcmp.S` provides the ARC optimized `memcmp` string/memory primitive.

## Important APIs and Data Structures

Important APIs are exported assembler symbols and aliases for `memcmp. Register aliases`, `ENTRY`, `END`, and alias macros define the ABI boundary. Detected aliases: memcmp, memcmp,bcmp.

## Control Flow

The assembly handles alignment and endian-specific fast paths, then loops over word-sized chunks before finishing tail bytes. Conditional sections adapt the implementation for ARC700, ARCHS, ARC64, and endian variants.

## Dependencies

Direct dependencies: `<sysdep.h>`, `<features.h> Major configuration guards include __LITTLE_ENDIAN__`, `defined(__ARC700__) || defined(__ARCHS__)`, `__HS__`, `(__ARC64_ARCH32__)`, `__UCLIBC_SUSV3_LEGACY__`.

## Integration Points

It integrates with `libc/string/Makefile.in`, which can prefer `arc` assembly over generic C implementations when `UCLIBC_HAS_STRING_ARCH_OPT` is enabled.

## Risks

Risks include ABI register preservation mistakes, unaligned-access assumptions, endian-specific bugs, overlap handling differences between memcpy/memmove-like paths, and duplicate symbols when generic fallbacks are not filtered.

## Test and Build Signals

Signals are successful `arc` assembly builds, libc link tests for the exported symbol, and string/memory conformance tests covering zero length, small tails, unaligned addresses, overlap where applicable, and large buffers.
