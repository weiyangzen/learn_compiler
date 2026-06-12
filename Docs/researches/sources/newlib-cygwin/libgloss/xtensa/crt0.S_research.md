# Research: sources/newlib-cygwin/libgloss/xtensa/crt0.S

## Purpose

This dummy Xtensa startup file is only for compilation tests and directly jumps to `main`.

## Important APIs/Data Structures

- Exported `_start`.
- Loads `main` into `a4` and jumps with `jx a4`.
- Performs no stack, BSS, argv, or exit setup.

## Control Flow

Execution enters `_start` and immediately transfers to `main` without preserving a return path.

## Dependencies

It depends only on the `main` symbol and Xtensa assembly syntax.

## Integration Points

`Makefile.inc` includes it as a generic `crt0.o` alongside full `crt1` startup files.

## Risks

It is not a complete runtime startup. Programs needing initialized C state must use the board or simulator crt1 path.

## Test/Build Signals

Build signal is successful assembly and a compile-only link. Runtime use should be limited to trivial tests.
