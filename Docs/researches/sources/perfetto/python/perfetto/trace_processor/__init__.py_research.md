# Research: sources/perfetto/python/perfetto/trace_processor/__init__.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/perfetto/trace_processor/__init__.py`
Purpose: package re-export surface for the trace processor Python API.

Important symbols/configuration: re-exports `TraceProcessor`, `TraceProcessorConfig`, `TraceProcessorException`, `TraceProcessorHttp`, and `TraceReference`.

Dependencies/integration: thin facade over `perfetto.trace_processor.api` and `http`, giving callers a short import path.

Risks/study notes: no local logic; API surface stability is controlled entirely by imported modules.
