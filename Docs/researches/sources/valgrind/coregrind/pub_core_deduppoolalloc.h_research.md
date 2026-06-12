# Research: sources/valgrind/coregrind/pub_core_deduppoolalloc.h

## Purpose
Provides the core-facing include for the deduplicating pool allocator.

## Important APIs/Data Structures
No core-only declarations are present; allocator APIs are inherited from `pub_tool_deduppoolalloc.h`.

## Control Flow
There is no runtime flow in this header. Users include it to allocate pooled objects while avoiding duplicated stored copies.

## Dependencies
Depends directly on `pub_tool_deduppoolalloc.h`.

## Integration Points
Used by modules such as xtree output to deduplicate repeated strings while writing reports.

## Risks
Behavior and ownership rules are defined outside this wrapper. Callers must understand whether returned pointers are pooled and when the pool can be deleted.

## Test/Build Signals
Compile inclusion verifies the wrapper. Allocator tests should target duplicate insertion, pool lifetime, and cleanup in the implementation.
