# Research: sources/newlib-cygwin/newlib/libc/machine/xstormy16/Makefile.inc

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/xstormy16/Makefile.inc` registers the xstormy16 machine-specific source files with newlib's `libc_a_SOURCES` build list.

## Important APIs and Data Structures

- Build-list payload for `xstormy16`: `setjmp.S` plus the tiny-malloc wrapper compilation units.
- Allocator state is centered on `struct freelist_entry`, global `__malloc_end`, and global `__malloc_freelist` when `tiny-malloc.c` bodies are enabled.

## Control Flow

The Automake fragment appends `setjmp.S` plus the tiny-malloc wrapper compilation units to `libc_a_SOURCES`; the Xtensa fragment also adds a conditional CPPFLAGS block for the ESP32 PSRAM cache workaround.

## Dependencies

The file depends on newlib malloc/reentrancy declarations and Xstormy16 stack-pointer/heap-direction assumptions.

## Integration Points

This fragment is included by the surrounding newlib machine build to add xstormy16-specific implementation files to `libc.a`.

## Risks

Omitting a source from `libc_a_SOURCES` silently removes machine overrides and can expose generic code that does not match the target ABI.

## Test and Build Signals

Source size signal: 14 lines. configure/build should include exactly the listed machine sources in `libc.a` for this target; allocator tests should exercise allocation, free/coalescing, realloc growth/shrink, calloc zeroing, alignment, valloc, and exhaustion near the stack gap.
