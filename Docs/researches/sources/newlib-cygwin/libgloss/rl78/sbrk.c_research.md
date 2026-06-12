# Research: sources/newlib-cygwin/libgloss/rl78/sbrk.c

## Purpose
Implements RL78 heap growth for newlib allocation.

## Important APIs/Data Structures
Exports `_sbrk(int adj)` and weak alias `sbrk`; uses linker symbol `end`, static `heap`, and the current stack address as a heap limit heuristic.

## Control Flow
Records the old heap pointer, advances it by `adj`, compares against the current stack location, and returns the old pointer or `(char *)-1` on collision.

## Dependencies
Depends on linker symbol `end` and RL78 stack/heap growth assumptions.

## Integration Points
Built into RL78 `libsim.a` as malloc's backing store.

## Risks
The stack collision test is approximate and does not set a detailed errno path.

## Test/Build Signals
Malloc stress tests under RL78 simulator are the useful signal.
