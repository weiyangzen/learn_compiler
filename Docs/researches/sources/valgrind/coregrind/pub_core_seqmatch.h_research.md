# Research: sources/valgrind/coregrind/pub_core_seqmatch.h

## Purpose
Provides the core-facing include for generic sequence matching with `*` and `?` wildcard support.

## Important APIs/Data Structures
No core-only declarations are present; sequence matching APIs come from `pub_tool_seqmatch.h`.

## Control Flow
This header has no local flow. Runtime matching is performed by the underlying generic and string-specialized matcher.

## Dependencies
Depends on `pub_tool_seqmatch.h`.

## Integration Points
Used by option filters and pattern matching such as child trace skips, soname patterns, symbol requirements, and redirection matching.

## Risks
Wildcard semantics must remain consistent across all option consumers. Edge cases include empty patterns and path/name separators.

## Test/Build Signals
Matcher tests should cover literal, `?`, `*`, empty, anchored-equivalent, and multi-pattern option use cases.
