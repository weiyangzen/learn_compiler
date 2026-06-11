# Research: sources/perfetto/python/example.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/example.py`
Purpose: minimal CLI example showing how to instantiate `TraceProcessor`, run SQL, optionally use pandas, run a metric, and close cleanly.

Important symbols/configuration: parses `--address`, `--binary`, `--file`; constructs `TraceProcessorConfig(bin_path=args.binary)`; chooses among local trace, remote address, or both. Uses `QueryResultIterator` via `tp.query(...)`.

Dependencies/integration: depends on `perfetto.trace_processor` public API. Serves as documentation-by-example more than library logic.

Risks/study notes: error handling is intentionally coarse: missing address/file raises generic `Exception`, pandas conversion swallows all exceptions, and `am_metrics` is computed then unused. Good study entry point for API shape, not for production robustness.
