# Research: sources/valgrind/include/pub_tool_mallocfree.h

## Purpose

`pub_tool_mallocfree.h` declares Valgrind's high-level memory allocation APIs for tool-internal memory. The allocators are no-fail and support heap profiling cost centers.

## Important APIs and Data Structures

The main APIs are `VG_(malloc)`, `VG_(free)`, `VG_(calloc)`, `VG_(realloc)`, `VG_(realloc_shrink)`, `VG_(strdup)`, `VG_(out_of_memory_NORETURN)`, and `VG_(perm_malloc)`. Most allocating functions take a `cc` cost-center string. `VG_(perm_malloc)` allocates small permanent blocks aligned to a requested boundary and cannot be freed or reallocated.

## Control Flow

Tools allocate, reallocate, and free internal blocks through these wrappers. On allocation failure, the implementation aborts rather than returning NULL. Permanent allocations go through a separate lifetime path where blocks remain until process termination.

## Dependencies

It includes `pub_tool_basics.h` for primitive types. It underpins many container headers through `Alloc_Fn_t`/`Free_Fn_t` compatibility, even though those callback typedefs live in `pub_tool_basics.h`.

## Integration Points

Hash tables, OSets, pool allocators, debug-info structures, option parsing, and tool metadata use these allocators. Heap profiling uses the cost-center strings when `--profile-heap=yes`.

## Risks

Callers must not check for NULL as an out-of-memory signal; failure aborts. `VG_(perm_malloc)` blocks must not be passed to `VG_(free)` or `VG_(realloc)`. Cost-center strings should be static and meaningful for profiling. Shrinking realloc has a narrower contract than full realloc.

## Test and Build Signals

Signals include allocator smoke tests, realloc and shrink behavior, permanent allocation alignment checks, heap-profile attribution, and deliberate out-of-memory paths reaching `VG_(out_of_memory_NORETURN)`.
