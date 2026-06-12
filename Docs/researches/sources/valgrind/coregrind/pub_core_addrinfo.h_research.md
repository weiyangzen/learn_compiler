# Research: sources/valgrind/coregrind/pub_core_addrinfo.h

## Purpose
Provides the core-facing include for address information services while declaring no additional core-only API.

## Important APIs/Data Structures
All usable APIs and data structures are inherited from `pub_tool_addrinfo.h`; this file only supplies the core header guard and include boundary.

## Control Flow
There is no executable control flow. Compilation units include this header to gain the tool-visible address information contract.

## Dependencies
Depends directly on `pub_tool_addrinfo.h`.

## Integration Points
Core modules that need to describe or classify addresses include this header instead of reaching directly into implementation files.

## Risks
The main risk is assuming core-specific behavior exists here. Contract changes must be made in the tool-visible header or implementation, not in this shim.

## Test/Build Signals
Build failures would indicate include path or public contract breakage. Behavioral tests should target the underlying address info implementation rather than this wrapper.
