# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_string_resource.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_string_resource.h`
- Purpose: macro-driven registry of instrumentation/resource string identifiers.
- Important symbols: repeated `TBB_STRING_RESOURCE(NAME, "value")` entries for algorithms, flow-graph node kinds, ports, and optional `CODE_ADDRESS`.
- Dependencies/integration: meant to be included with `TBB_STRING_RESOURCE` defined by the includer; likely feeds profiling or tracing resource tables.
- Configuration: `__TBB_FLOW_TRACE_CODEPTR` gates the `CODE_ADDRESS` resource.
- Risks/study notes: no include guards by design in the visible snippet, so it behaves like an X-macro list rather than a standalone header.
