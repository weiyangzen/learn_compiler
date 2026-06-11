# Research: sources/perfetto/python/test/bigtrace_gcs_manualtest.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/test/bigtrace_gcs_manualtest.py`
Purpose: manual test scaffold for Bigtrace against a real GCS bucket and GKE deployment.

Important symbols/configuration: hard-coded placeholders `TRACE_BUCKET_NAME`, `TRACE_PATH`, `ORCHESTRATOR_ADDRESS`, and `QUERY_RESULT_COUNT`. Tests only cover valid/invalid GCS paths.

Dependencies/integration: requires external infrastructure; not suitable for hermetic CI as written.

Risks/study notes: `setUpClass` is defined without `@classmethod`, unlike the other manual/integration test. Constants must be edited before use.
