# Research: sources/perfetto/python/test/bigtrace_api_integrationtest.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/test/bigtrace_api_integrationtest.py`
Purpose: integration tests for distributed Bigtrace querying against local worker/orchestrator processes.

Important symbols/configuration: `setUpClass` spawns three workers plus one orchestrator, then creates a `perfetto.bigtrace.api.Bigtrace` client. Tests validate simple counts, `INCLUDE PERFETTO MODULE`, and error handling for empty/invalid trace address formats and unauthenticated GCS.

Dependencies/integration: depends on `WORKER_PATH`, `ORCHESTRATOR_PATH`, sample trace files, and an external `perfetto.bigtrace.api` package not shown here.

Risks/study notes: heavy integration fixture with fixed localhost ports; failures can come from process startup timing, networking, or external binaries rather than Python logic alone.
