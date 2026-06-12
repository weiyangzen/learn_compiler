# Research: sources/uclibc-ng/libc/stdio/fflush_unlocked.c

## Purpose
Selector file that builds `fflush_unlocked` from `fflush.c`.

## Important APIs/Data Structures
Defines `__DO_UNLOCKED` and includes `fflush.c`, selecting the unlocked branch plus open-list cleanup helper when configured.

## Control Flow
Runtime behavior is the `fflush_unlocked` control flow from `fflush.c`.

## Dependencies
Depends on `fflush.c`, `_stdio.h`, buffering and thread macros.

## Integration Points
Provides the unlocked symbol used internally and by public callers.

## Risks
Wrong build selection can omit internal `fflush_unlocked` required by other stdio files.

## Test/Build Signals
Build should link callers of `fflush_unlocked`; runtime tests mirror `fflush.c`.
