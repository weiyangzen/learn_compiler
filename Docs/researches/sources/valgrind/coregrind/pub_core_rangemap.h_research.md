# Research: sources/valgrind/coregrind/pub_core_rangemap.h

## Purpose
Provides the core-facing include for a range map whose keys exactly cover all host-word values.

## Important APIs/Data Structures
No core-only declarations are present; range map contracts come from `pub_tool_rangemap.h`.

## Control Flow
There is no local control flow. Runtime behavior is range splitting, value assignment, and lookup in the implementation.

## Dependencies
Depends on `pub_tool_rangemap.h`.

## Integration Points
Useful for address/value classification where all `UWord` ranges must be covered without gaps.

## Risks
Correctness depends on maintaining exact coverage and non-overlapping ranges. Boundary values near zero and word maximum are high-risk.

## Test/Build Signals
Range-map tests should cover split/merge behavior, full-domain coverage, boundary addresses, and value lookup after updates.
