# Research: sources/perfetto/python/perfetto/batch_trace_processor/api.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/perfetto/batch_trace_processor/api.py`
Purpose: high-level API for running queries/metrics/functions across many traces in parallel.

Important symbols/configuration: `FailureHandling`, `BatchTraceProcessorConfig`, `Stats`, and `BatchTraceProcessor`. Core methods are `metric`, `query`, `query_and_flatten`, `query_polars`, `query_and_flatten_polars`, `query_single_result`, `execute`, and `close`. Uses `ResolverRegistry` to resolve trace references and separate executors for load vs query phases.

Dependencies/integration: layered over `perfetto.trace_processor.api.TraceProcessor`, URI resolvers, pandas, and optional polars. Platform-specific executor customization comes from `PlatformDelegate`.

Risks/study notes: error handling only special-cases `TraceProcessorException` during execution, returning empty pandas frames under `INCREMENT_STAT`; arbitrary exceptions during execution are not normalized here. Resource management is manual but supports context-manager use. Load parallelism is capped at `MAX_LOAD_WORKERS = 32`, query parallelism defaults to CPU count.
