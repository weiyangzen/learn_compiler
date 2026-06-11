# Research: sources/perfetto/python/test/api_integrationtest.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/test/api_integrationtest.py`
Purpose: end-to-end tests for `TraceProcessor`, resolver metadata behavior, trace loading modes, SQL package injection, trace summary APIs, and some batch-trace flows.

Important symbols/configuration: defines test resolvers `SimpleResolver` and `RecursiveResolver`, observer `SimpleObserver`, helper constructors `create_batch_tp`, `create_tp`, and many `TestApi` cases covering invalid traces, subprocess startup failure, path/file/generator loading, metadata merging, `extra_flags`, `add_sql_packages`, and `trace_summary` textproto/binary modes.

Dependencies/integration: depends on built binaries via env vars from `run_tests.py`, real test trace files, `BatchTraceProcessor`, pandas frame equality, and `ProtoFactory`.

Risks/study notes: comments about “metadata should be empty” conflict with assertions that direct path loads include `{'_path': ...}`. Coverage is strong for the public API surface but assumes backend shell behavior and sample trace fixtures.
