# Research: sources/newlib-cygwin/newlib/libc/stdlib/mbsinit.c

## Purpose

`mbsinit.c` implements `mbsinit()`, which reports whether an `mbstate_t` object is in the initial conversion state.

## Important APIs/Data Structures

- `mbsinit(const mbstate_t *ps)` returns nonzero when `ps` is `NULL` or has zero internal count.

## Control Flow

The function checks for a null state pointer first, then tests the state's `__count` field.

## Dependencies

`reent.h`, `wchar.h`, `stdlib.h`, `stdio.h`, and `errno.h` provide type declarations and libc context.

## Integration Points

Restartable conversion callers use this helper to determine whether a state object can be reused or whether an incomplete/stateful sequence is pending.

## Risks

- The implementation assumes `__count == 0` captures all initial-state cases for the supported encodings.
- Backends that overload `__count` for richer state must keep zero as the initial marker.

## Test/Build Signals

Tests should call `mbsinit(NULL)`, a zeroed state, a state after complete conversion, and a state after an incomplete stateful sequence.
