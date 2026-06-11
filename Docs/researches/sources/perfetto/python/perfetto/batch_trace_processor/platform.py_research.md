# Research: sources/perfetto/python/perfetto/batch_trace_processor/platform.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/perfetto/batch_trace_processor/platform.py`
Purpose: platform extension hook for customizing thread-pool executors used by `BatchTraceProcessor`.

Important symbols/configuration: `PlatformDelegate.create_query_executor()` and `create_load_executor()` both default to `None`.

Dependencies/integration: imported and instantiated in `batch_trace_processor.api`; external/internal builds can replace `PLATFORM_DELEGATE` with a subclass.

Risks/study notes: default behavior is intentionally no-op; custom delegates must preserve executor semantics expected by the batch API.
