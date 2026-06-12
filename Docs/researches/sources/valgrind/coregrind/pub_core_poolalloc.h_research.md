# Research: sources/valgrind/coregrind/pub_core_poolalloc.h

## Purpose
Provides the core-facing include for a simple pool allocator.

## Important APIs/Data Structures
No core-only declarations are present; pool allocator types and functions come from `pub_tool_poolalloc.h`.

## Control Flow
This header has no runtime flow. Callers allocate and release objects through the underlying pool API.

## Dependencies
Depends on `pub_tool_poolalloc.h`.

## Integration Points
Used where many same-lifetime or similarly sized allocations benefit from pooled management.

## Risks
Pool lifetime and object ownership must be respected. This wrapper does not define cleanup or duplication behavior.

## Test/Build Signals
Allocator tests should cover pool creation, repeated allocation, bulk cleanup, alignment, and caller-supplied allocator behavior.
