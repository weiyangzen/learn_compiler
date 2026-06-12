# Research: sources/newlib-cygwin/newlib/libc/stdlib/reallocf.c

## Purpose
Implements BSD `reallocf`, a realloc variant that frees the original pointer if resizing fails.

## Important APIs/Data Structures
Exports `_reallocf_r(struct _reent *, void *, size_t)` and, unless `_REENT_ONLY`, `reallocf(void *, size_t)`.

## Control Flow
The reentrant function calls `_realloc_r`. If it returns `NULL` and the original pointer was non-null, `_free_r` releases the original allocation. The public wrapper passes `_REENT`.

## Dependencies
Includes `<sys/cdefs.h>` and `<stdlib.h>`, and depends on `_realloc_r` and `_free_r`.

## Integration Points
Adds convenience semantics on top of Newlib's allocator. Useful for callers that want failure to consume the old allocation.

## Risks
Unlike `realloc`, failure invalidates the original pointer. Callers must not use `ptr` after a null return unless `ptr` was initially null.

## Test/Build Signals
Tests should simulate allocation failure and verify the old block is freed, while successful resize preserves contents according to allocator behavior.
