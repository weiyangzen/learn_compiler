# Research: sources/valgrind/coregrind/pub_core_guest.h

## Purpose
Provides the core-facing include for guest state definitions.

## Important APIs/Data Structures
No core-only declarations are added; guest architecture state definitions come from `pub_tool_guest.h`.

## Control Flow
There is no direct control flow. Core modules include this to access VEX guest state structures.

## Dependencies
Depends on `pub_tool_guest.h`.

## Integration Points
Machine state, thread state, dispatcher, stack unwinding, and translation code all rely on consistent guest state layouts.

## Risks
Layout changes in the underlying guest state can break offset macros and assembly assumptions elsewhere.

## Test/Build Signals
Architecture builds and dispatcher/machine tests validate guest state compatibility.
