# Research: sources/uclibc-ng/libc/stdio/fgetc_unlocked.c

## Purpose
Selector file that builds unlocked byte input symbols from `fgetc.c`.

## Important APIs/Data Structures
Defines `__DO_UNLOCKED and includes fgetc.c`, `emitting __fgetc_unlocked`, `fgetc_unlocked`, `and getc_unlocked` aliases.

## Control Flow
Runtime control flow is the unlocked branch described in `fgetc.c`.

## Dependencies
Depends on `fgetc.c` and all of its internal read helpers.

## Integration Points
Provides internal and public unlocked byte input used throughout stdio.

## Risks
Macro selection errors can break many input functions that call `__fgetc_unlocked`.

## Test/Build Signals
Build should export unlocked aliases; runtime tests should exercise the same byte input cases as `fgetc.c`.
