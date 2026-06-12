# Research: sources/valgrind/coregrind/pub_core_replacemalloc.h

## Purpose
Declares the function table passed to replacement malloc preload code so tools can intercept allocation APIs.

## Important APIs/Data Structures
Defines `struct vg_mallocfunc_info` with tool callbacks for malloc/new/new[]/aligned variants, memalign, calloc, free/delete variants, realloc, usable size, mallinfo/mallinfo2, and malloc behavior flags.

## Control Flow
Replacement malloc code requests this table through client request machinery and calls back into tool-provided allocation handlers for each intercepted API.

## Dependencies
Includes `pub_tool_replacemalloc.h` and `pub_core_mallocfree.h` for mallinfo structures.

## Integration Points
Connects preload replacement malloc objects, tools such as Memcheck/Massif, client allocation calls, and option flags like malloc tracing or realloc-zero semantics.

## Risks
Function pointer signatures must match preloaded wrapper expectations. Platform-guarded mallinfo fields affect ABI. Aligned delete/new variants require correct size/alignment propagation.

## Test/Build Signals
Tests should cover all allocation families, aligned allocation/deallocation, realloc-zero policy, usable size, mallinfo APIs, and tool callback dispatch.
