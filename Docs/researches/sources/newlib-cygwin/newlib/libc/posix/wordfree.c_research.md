# Research: sources/newlib-cygwin/newlib/libc/posix/wordfree.c

## Purpose
Implements `wordfree` for the private extended word vector allocated by newlib `wordexp`.

## Important APIs/Data Structures
`wordfree(wordexp_t *)`, `WE_WORDV_TO_EXT_WORDV`, `ext_wordv_t`, and the `ewords_entry` singly-linked list.

## Control Flow
The function ignores null inputs and null `we_wordv`, recovers the extended allocation from the public pointer, removes and frees every stored word block, frees the vector owner, and clears `we_wordv`.

## Dependencies
`wordexp.h`, `wordexp2.h`, `sys/queue.h`, `free`, and the allocation discipline in `wordexp.c`.

## Integration Points
Called directly by users and internally by `wordexp` when `WRDE_REUSE` is passed.

## Risks
Only `we_wordv` is cleared; other public fields such as `we_wordc` are left to callers or subsequent `wordexp` initialization. It assumes the vector was allocated by this implementation.

## Test/Build Signals
Compiled only when `_NO_WORDEXP` is not defined. Tests should include null, empty, offset, appended, and reused wordexp objects under leak checking.
