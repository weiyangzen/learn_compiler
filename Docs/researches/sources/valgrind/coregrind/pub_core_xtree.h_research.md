# Research: sources/valgrind/coregrind/pub_core_xtree.h

## Purpose
This header exposes Valgrind's xtree API to core code by forwarding to `pub_tool_xtree.h`. An xtree is a tree of stack traces with associated data, used for structured profiling/reporting.

## Important APIs/Data Structures
- Actual xtree types and APIs are defined in `pub_tool_xtree.h`.
- The header declares no core-only exports.
- It serves as the core-side public include for stack-trace tree data structures.

## Control Flow
Core users include this header, create or update xtrees through the shared API, and eventually emit or consume report data. Stack-trace capture and tree aggregation behavior is defined by the shared implementation.

## Dependencies
The only direct dependency is `pub_tool_xtree.h`.

## Integration Points
The wrapper integrates core modules with tool-facing xtree consumers, including memory profiling/reporting features. It pairs naturally with `pub_core_xtmemory.h` for memory-specific xtree reports.

## Risks
Since tools and core share the API, representation or semantic changes have a broad impact. Incorrect stack-trace keys or aggregation values can distort profiling output even if compilation succeeds.

## Test/Build Signals
Compile signals come from xtree users. Runtime signals include xtree report generation, stack-trace aggregation accuracy, and tool output tests that compare expected tree reports.
