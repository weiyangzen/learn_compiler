# Research: sources/newlib-cygwin/newlib/libc/machine/w65/Makefile.inc

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/w65/Makefile.inc` registers the w65 machine-specific source files with newlib's `libc_a_SOURCES` build list.

## Important APIs and Data Structures

- Build-list payload for `w65`: `udivhi3.S`, `umodhi3.S`, `smulhi3.S`, `lshrhi.S`, `sdivhi3.S`, `mulsi3.c`, `divsi3.c`, and `cmpsi.c`.
- Runtime helper APIs use compiler-known names such as `__divsi3`, `__modsi3`, `__udivsi3`, `__umodsi3`, `__mulsi3`, and `__cmpsi2`.

## Control Flow

The Automake fragment appends `udivhi3.S`, `umodhi3.S`, `smulhi3.S`, `lshrhi.S`, `sdivhi3.S`, `mulsi3.c`, `divsi3.c`, and `cmpsi.c` to `libc_a_SOURCES`; the Xtensa fragment also adds a conditional CPPFLAGS block for the ESP32 PSRAM cache workaround.

## Dependencies

The file depends on compiler runtime helper naming conventions for W65 arithmetic lowering.

## Integration Points

This fragment is included by the surrounding newlib machine build to add w65-specific implementation files to `libc.a`.

## Risks

Omitting a source from `libc_a_SOURCES` silently removes machine overrides and can expose generic code that does not match the target ABI.

## Test and Build Signals

Source size signal: 3 lines. configure/build should include exactly the listed machine sources in `libc.a` for this target; compiler-rt style tests should compare helper results against C operators over signed, unsigned, boundary, and shift-count cases.
