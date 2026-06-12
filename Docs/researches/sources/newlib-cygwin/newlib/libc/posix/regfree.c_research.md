# Research: sources/newlib-cygwin/newlib/libc/posix/regfree.c

## Purpose
`regfree.c` releases memory owned by a compiled regular expression.

## Important APIs/data structures
The public API is `void regfree(regex_t *preg)`. It validates `preg->re_magic` and `g->magic`, then frees `struct re_guts` members: `strip`, `sets`, `setbits`, `must`, biased `charjump`, `matchjump`, and finally the `re_guts` itself.

## Control flow
The function returns immediately for invalid or already-cleared regex objects. For valid objects, it clears magic values to mark them invalid, conditionally frees each allocated pointer, adjusts `charjump` back from its `CHAR_MIN` bias before freeing, and frees the guts structure.

## Dependencies
The file is excluded under `_NO_REGEX`. It includes regex, stdlib, limits, `utils.h`, and `regex2.h`, and depends on allocation ownership conventions from `regcomp.c`.

## Integration points
This is the cleanup counterpart to `regcomp.c`; applications must call it after successful `regcomp`. Its free logic must stay synchronized with all allocations stored in `struct re_guts`.

## Risks
Freeing a biased `charjump` pointer incorrectly would corrupt the allocator, hence the explicit `&g->charjump[CHAR_MIN]`. If `regcomp.c` adds fields and `regfree.c` is not updated, leaks result. Double free is avoided by magic clearing, but concurrent use of a regex while freeing is unsafe.

## Test/build signals
Tests should compile and free simple and complex regexes, include required-literal optimizations that allocate jump tables, call `regfree` on invalid or partially initialized objects, and run leak/allocator checks.
