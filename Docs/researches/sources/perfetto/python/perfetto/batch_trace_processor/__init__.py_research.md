# Research: sources/perfetto/python/perfetto/batch_trace_processor/__init__.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/perfetto/batch_trace_processor/__init__.py`
Purpose: re-export surface for the batch trace processor package.

Important symbols/configuration: imports and exposes `TraceListReference`, `BatchTraceProcessorConfig`, and `BatchTraceProcessor`.

Dependencies/integration: thin convenience layer over `api.py`.

Risks/study notes: no logic; API stability depends entirely on the imported symbols.
