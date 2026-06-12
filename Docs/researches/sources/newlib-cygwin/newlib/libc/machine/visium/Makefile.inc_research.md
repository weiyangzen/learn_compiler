# Research: sources/newlib-cygwin/newlib/libc/machine/visium/Makefile.inc

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/visium/Makefile.inc` registers the visium machine-specific source files with newlib's `libc_a_SOURCES` build list.

## Important APIs and Data Structures

- Build-list payload for `visium`: `memcpy.c`, `memset.c`, `memmove.c`, and `setjmp.S`.

## Control Flow

The Automake fragment appends `memcpy.c`, `memset.c`, `memmove.c`, and `setjmp.S` to `libc_a_SOURCES`; the Xtensa fragment also adds a conditional CPPFLAGS block for the ESP32 PSRAM cache workaround.

## Dependencies

The file depends on Visium ABI assumptions plus local machine helper headers.

## Integration Points

This fragment is included by the surrounding newlib machine build to add visium-specific implementation files to `libc.a`.

## Risks

Omitting a source from `libc_a_SOURCES` silently removes machine overrides and can expose generic code that does not match the target ABI.

## Test and Build Signals

Source size signal: 1 lines. configure/build should include exactly the listed machine sources in `libc.a` for this target.
