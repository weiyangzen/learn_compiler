# Research: sources/valgrind/coregrind/pub_core_xtmemory.h

## Purpose
This header exposes support functions for xtree memory reports to core code by forwarding to `pub_tool_xtmemory.h`. It contains no core-only API.

## Important APIs/Data Structures
- Actual xtmemory types and helper functions are defined in `pub_tool_xtmemory.h`.
- The module supports xtree memory reporting, introduced for tools that aggregate memory data in execution trees.
- This file provides only the guarded core include wrapper.

## Control Flow
Core code that needs xtmemory helpers includes this wrapper and calls the shared tool/core API. The report data flow is defined by the tool header and the implementation, not by this file.

## Dependencies
The only direct dependency is `pub_tool_xtmemory.h`.

## Integration Points
This wrapper ties core users to the same xtmemory API available to tools. It integrates conceptually with `pub_core_xtree.h` and the `m_xtree`/`m_xtmemory` implementation areas.

## Risks
Because the API is shared, changes can affect tool output formats or core report generation. The lack of core-only declarations means any needed core specialization must happen elsewhere.

## Test/Build Signals
Compile signals come from xtmemory report users. Runtime signals include xtree memory report generation, output formatting, and tool tests that validate memory aggregation.
