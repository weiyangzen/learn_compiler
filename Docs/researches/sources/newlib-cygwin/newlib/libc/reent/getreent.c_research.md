# Research: sources/newlib-cygwin/newlib/libc/reent/getreent.c

## Purpose
Provides `__getreent`, returning the current reentrancy structure pointer.

## Important APIs/Data Structures
`__getreent()` and `_REENT`.

## Control Flow
The function simply returns `_REENT`, allowing callers and tooling to retrieve the active thread/global reent object through a function symbol.

## Dependencies
`_ansi.h` and `reent.h`.

## Integration Points
Integrates with newlib errno and reentrant state access, especially when `_REENT` may be thread-local or target-defined.

## Risks
It trusts the `_REENT` macro/configuration entirely; no null or initialization checks are performed here.

## Test/Build Signals
Always listed in the reent make fragment. Tests should compare `__getreent()` with `_REENT` under global and thread-local configurations.
