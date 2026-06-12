# Research: sources/newlib-cygwin/newlib/libc/machine/z8k/memmove.S

## Purpose
`memmove.S` implements the Z8000 machine version of `memmove`, copying memory correctly even when source and destination ranges overlap.

## Important APIs/data structures
The exported symbol is `_memmove`. The file relies on the `memmove_entry` label exported by `memcpy.S` for forward-copy cases. It uses segmented register pairs under `__Z8001__` and regular registers otherwise, with alternate stack argument loading under `__STD_CALL__`.

## Control flow
The function checks for zero length, then tests whether the destination is at or before the source or beyond the end of the source range. Non-destructive cases jump to `memmove_entry` for the same forward copy used by `memcpy`. Destructive overlap sets source and destination pointers to the last byte of each range and copies backward. It chooses byte or word backward block moves based on alignment and handles a trailing odd byte.

## Dependencies
The implementation depends on Z8000 compare, add/subtract, and reverse block move instructions such as `lddr` and `lddrb`. It also depends on `memcpy.S` being linked in the same archive because `memmove_entry` is an external local integration label.

## Integration points
This source supplies libc's Z8K `memmove`. Its forward-copy delegation reduces duplication but makes it tightly coupled to `memcpy.S` register conventions and label naming.

## Risks
Overlap boundary checks are the core correctness risk: `dest == src + length` is non-overlapping, while `src < dest < src + length` must copy backward. Off-by-one pointer adjustment before reverse copy can duplicate or skip bytes. Like other Z8K routines, segmented length handling ignores high words in comments for some paths.

## Test/build signals
Tests should cover no overlap, exact boundary overlap, forward overlap, backward overlap, zero length, length one, odd/even alignments, and odd lengths. Link tests should ensure `memmove_entry` is resolved from the `memcpy` object.
