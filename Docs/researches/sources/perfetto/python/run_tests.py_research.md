# Research: sources/perfetto/python/run_tests.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/run_tests.py`
Purpose: repository-local Python test runner that wires env vars to built binaries and assembles a `unittest` suite.

Important symbols/configuration: requires `numpy` and `pandas`; expects positional `host_out_path`; sets `SHELL_PATH`, `ORCHESTRATOR_PATH`, `WORKER_PATH`, and `ROOT_DIR`. It conditionally includes `bigtrace_api_integrationtest` only if `WORKER_PATH` exists.

Dependencies/integration: imports the test modules directly and is tightly coupled to a built host output tree.

Risks/study notes: test discovery is manual, so new modules must be added here. The dependency gate only checks `numpy`/`pandas`, not optional `polars`.
