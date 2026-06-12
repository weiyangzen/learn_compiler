# Research: sources/newlib-cygwin/libgloss/v850/crt1.c

## Purpose

`crt1.c` provides the V850 `__main()` constructor runner used by startup code before calling the user program.

## Important APIs/Data Structures

- Public entry point: `__main()`.
- Uses linker arrays `__ctors` and `__ctors_end`.
- Static `initialized` guard prevents repeated constructor execution.

## Control Flow

`__main` checks the guard, marks initialization complete, then walks constructor pointers backward from `__ctors_end` to `__ctors`, invoking each function.

## Dependencies

It depends on linker-provided constructor-array bounds and on `crt0.S` calling `___main`/`__main` before `_main`.

## Integration Points

This file balances the destructor logic in `_exit.c` and supplies C++ global-constructor support for the V850 simulator library.

## Risks

Constructor order and symbol naming must match the linker script and compiler output. Reentrant calls during construction are skipped after `initialized` is set.

## Test/Build Signals

A C++ link/run test with global objects should verify constructors run once before `main`.
