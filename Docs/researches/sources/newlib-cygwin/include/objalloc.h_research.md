# Research: sources/newlib-cygwin/include/objalloc.h

## Purpose

`objalloc.h` declares a simple object-allocation arena API. It is a malloc-backed specialization of obstacks for code that allocates many blocks, frees all memory at once, or rolls back to a previously allocated block.

## Important APIs/Data Structures

`struct objalloc` holds the current allocation pointer, remaining current-space count, and a chunk list pointer. `OBJALLOC_ALIGN` is computed from `struct objalloc_align` to align allocations like a `double`. Public APIs are `objalloc_create`, `_objalloc_alloc`, `objalloc_alloc`, `objalloc_free`, and `objalloc_free_block`. The GCC/STDC macro version of `objalloc_alloc` performs fast inline bump allocation and falls back to `_objalloc_alloc` when the current chunk lacks space.

## Control Flow

Callers create an arena with `objalloc_create`, allocate blocks through `objalloc_alloc`, optionally roll back to an older block with `objalloc_free_block`, and finally destroy the arena with `objalloc_free`. The macro path rounds zero-length allocations up to one byte, aligns the length, advances `current_ptr`, decreases `current_space`, and returns the previous pointer when possible.

## Dependencies

The header includes `ansidecl.h` and conditionally `<stddef.h>` for `offsetof`. The implementation depends on malloc-backed chunks and on `_objalloc_alloc` handling slow-path allocation. The macro uses GNU statement expressions when `__GNUC__` and standard C are available.

## Integration Points

This allocator is useful in BFD/libiberty-style code that builds temporary object graphs, symbol records, or parser state with arena lifetime. It offers an obstack-like interface without requiring callers to configure obstack allocation hooks.

## Risks

Callers must not allocate `struct objalloc` directly or inspect fields outside the macro contract. `objalloc_free_block` frees the named block and all newer allocations, so stale pointers after that block become invalid. The alignment calculation is conservative but tied to `double`; types with stricter alignment may need care. The inline macro assumes a valid arena pointer and can expose internal fields.

## Test/Build Signals

Build signals include compilation through both GNU macro and non-GNU function paths. Runtime signals include non-null arena creation, aligned allocations, correct zero-length allocation behavior, slow-path chunk growth, rollback freeing of recent allocations, and full cleanup without leaks or double frees.
