# Research: sources/perfetto/python/perfetto/trace_processor/http.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/perfetto/trace_processor/http.py`
Purpose: low-level HTTP RPC client for the trace processor shell.

Important symbols/configuration: `TraceProcessorHttp` opens one `http.client.HTTPConnection` and exposes RPC-shaped methods: `execute_query`, `compute_metric`, `trace_summary`, `parse`, `notify_eof`, `status`, and metatrace helpers.

Dependencies/integration: builds request/response protos via `ProtoFactory`; used exclusively by higher-level `TraceProcessor`.

Risks/study notes: no retries, no explicit timeout management, and no status-code checks beyond attempting to parse the response body as a proto. Connection reuse is stateful, so bad server behavior can poison subsequent calls.
