# Research: sources/valgrind/coregrind/pub_core_hashtable.h

## Purpose
Provides the core-facing include for Valgrind's generic hashtable implementation.

## Important APIs/Data Structures
No core-only declarations are present; all API and data structure definitions come from `pub_tool_hashtable.h`.

## Control Flow
This header only forwards the hashtable contract. Runtime operations are insertion, lookup, deletion, and iteration in the underlying implementation.

## Dependencies
Depends on `pub_tool_hashtable.h`.

## Integration Points
Used by core modules needing generic keyed collections while sharing the tool-visible hashtable API.

## Risks
Callers must follow ownership and key-equality conventions from the tool header. This wrapper does not add core-specific safety.

## Test/Build Signals
Compile inclusion is the header signal. Data-structure tests should target collisions, deletion during iteration, and allocator lifetime in the implementation.
