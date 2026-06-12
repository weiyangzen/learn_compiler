# Research: sources/uclibc-ng/libc/sysdeps/linux/tile/bits/endian.h

## Purpose

`bits/endian.h` declares the Tile byte order used by libc headers.

## Important APIs and Data Structures

Visible declarations include macros `__BYTE_ORDER`, types or tagged layouts none detected, functions none detected, and assembly/public labels none detected. Direct include inputs are none detected.

## Control Flow

Header behavior is preprocessor-driven. Include guards and feature-test conditions select the byte-order macros visible to libc internals or applications; notable gates are `_ENDIAN_H`, `defined __BIG_ENDIAN__`. There is no runtime loop, but the chosen constants and layouts determine how compiled callers interact with the kernel and libc ABI.

## Dependencies

The file depends on the Tile Linux ABI, compiler preprocessing, and local include inputs none detected. For public `bits/` and `sys/` headers, surrounding uClibc headers supply feature macros, typedef bases, errno, and syscall wrapper conventions.

## Integration Points

It integrates into the uClibc-ng Tile sysdeps include surface. Code that includes the corresponding public header receives these ABI constants, structure layouts, or inline helpers, so changes propagate into user objects as well as adjacent libc assembly and C wrappers.

## Risks

The byte-order macro is ABI-wide. A wrong value corrupts structure interpretation, network conversion assumptions, and soft-fp packing.

## Test and Build Signals

Useful signals are preprocessing the header with representative feature macros, compiling simple consumers, checking structure sizes and offsets against the expected kernel ABI, and building the target sysdeps tree with both static and shared libc configurations where applicable.
