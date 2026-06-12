# Research: sources/newlib-cygwin/winsup/cygwin/regex/regfree.c

## Purpose

`regex/regfree.c` releases memory allocated for compiled regular expressions. It invalidates the public `regex_t` and private `re_guts` magic fields before freeing owned allocations.

## Important APIs/Data Structures

The public API is `regfree(regex_t *preg)`.

Important data structures are `regex_t`, private `struct re_guts`, the strip buffer, `cset` array and its per-set `ranges`, `wides`, and `types` arrays, the `must` literal string, and Boyer-Moore `charjump` and `matchjump` tables.

## Control Flow

`regfree` first checks `preg->re_magic` and the private guts magic; invalid or already-freed objects return without action. It clears both magic values, frees the strip, iterates through all character sets freeing nested arrays, frees the set array, frees the must string, frees `charjump` from its shifted base pointer, frees `matchjump`, and finally frees `re_guts`.

## Dependencies

This file depends on `regex2.h` for `MAGIC1`, `MAGIC2`, `re_guts`, and `cset`, plus C `free`. It depends on `regcomp.c` allocation conventions, especially that `charjump` may point at an offset and must be freed via `&g->charjump[CHAR_MIN]`.

## Integration Points

`regcomp.c` calls `regfree` on failed compilation after partially filling `regex_t`. User code calls it after successful `regcomp`. It is also the cleanup counterpart for acceleration tables used by `engine.c`.

## Risks

The function silently ignores invalid magic values, which is forgiving but can hide misuse. It must mirror every allocation path in `regcomp.c`; adding new fields to `re_guts` requires updating this file. The shifted `charjump` pointer is a subtle ownership convention.

## Test/Build Signals

Tests should compile and free patterns with literals, bracket sets, wide/range/type csets, must strings, Boyer-Moore tables, and failed compilations that allocate partially. Memory-checking runs should show no leaks or double frees across repeated `regcomp`/`regfree` cycles.
