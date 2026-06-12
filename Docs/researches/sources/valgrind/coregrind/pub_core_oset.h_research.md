# Research: sources/valgrind/coregrind/pub_core_oset.h

## Purpose
Provides the core-facing include for the ordered set data structure.

## Important APIs/Data Structures
No core-only declarations are present; ordered set APIs come from `pub_tool_oset.h`.

## Control Flow
This header has no runtime flow. Callers use the underlying ordered set for duplicate-free insertion, lookup, and deletion.

## Dependencies
Depends on `pub_tool_oset.h`.

## Integration Points
Used by core/tool modules needing sorted or searchable collections with caller-defined ordering.

## Risks
Comparator consistency and element ownership are controlled by callers and the tool-visible contract. This wrapper adds no extra validation.

## Test/Build Signals
Data-structure tests should cover insertion, lookup, deletion, traversal order, and duplicate rejection in the implementation.
