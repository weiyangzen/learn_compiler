# Research: sources/newlib-cygwin/newlib/libc/machine/xtensa/Makefile.inc

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/xtensa/Makefile.inc` registers the xtensa machine-specific source files with newlib's `libc_a_SOURCES` build list.

## Important APIs and Data Structures

- Build-list payload for `xtensa`: `memcpy.S`, `memset.S`, `setjmp.S`, `strcmp.S`, `strcpy.S`, `strlen.S`, and `strncpy.S`, with optional ESP32 PSRAM cache-fix CPPFLAGS.

## Control Flow

The Automake fragment appends `memcpy.S`, `memset.S`, `setjmp.S`, `strcmp.S`, `strcpy.S`, `strlen.S`, and `strncpy.S`, with optional ESP32 PSRAM cache-fix CPPFLAGS to `libc_a_SOURCES`; the Xtensa fragment also adds a conditional CPPFLAGS block for the ESP32 PSRAM cache workaround.

## Dependencies

The file depends on Xtensa ABI, optional register windows, and `xtensa-asm.h` assembler helpers.

## Integration Points

This fragment is included by the surrounding newlib machine build to add xtensa-specific implementation files to `libc.a`.

## Risks

Omitting a source from `libc_a_SOURCES` silently removes machine overrides and can expose generic code that does not match the target ABI.

## Test and Build Signals

Source size signal: 8 lines. configure/build should include exactly the listed machine sources in `libc.a` for this target; Xtensa builds should assemble under windowed/call0-relevant configurations and run string/memory ABI tests.
