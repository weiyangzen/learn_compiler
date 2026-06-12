# Research: sources/newlib-cygwin/newlib/libm/machine/i386/i386mach.h

## Purpose

This assembly support header normalizes symbol and register spelling for i386 libm assembly files.

## Important APIs/Data Structures

- `SYM(x)` applies `__USER_LABEL_PREFIX__` to C-visible symbols.
- `REG(x)` applies `__REG_PREFIX__` to register names.
- Register aliases cover general-purpose, x87 stack, byte/word registers, and MMX names.
- `SOTYPE_FUNCTION` optionally emits ELF function type metadata.
- `__CLI` and `__STI` can be disabled for interrupt-sensitive builds.

## Control Flow

Assembly sources include this header, declare global `SYM(_f_*)` labels, and write portable register names such as `ebp`, `esp`, and `st0` through the macros.

## Dependencies

It depends on assembler preprocessor definitions such as `__USER_LABEL_PREFIX__`, `__REG_PREFIX__`, and optional local feature macros.

## Integration Points

All i386 `.S` math helpers in this group use it to remain compatible with toolchains that differ in leading underscores or register prefix syntax.

## Risks

Wrong symbol-prefix handling causes unresolved symbols; wrong register-prefix handling causes assembler failures. The header must stay lightweight because it is included from assembly, not C.

## Test/Build Signals

Build signals include successful assembly on ELF and underscore-prefixed targets. Link tests should confirm C callers resolve `_f_*` helper symbols emitted by `.S` files.
