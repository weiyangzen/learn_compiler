# Research: sources/perfetto/python/setup.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/setup.py`
Purpose: packaging metadata for the `perfetto` PyPI package.

Important symbols/configuration: `_version_from_changelog()` scans the top released `vX.Y` entry in `../CHANGELOG` and maps it to package version `0.X.Y`. `setup()` declares package list, ships `*.descriptor` under `perfetto.trace_processor`, and makes `protobuf` mandatory with optional `numpy`/`pandas`/`polars` extras.

Dependencies/integration: uses `distutils.core.setup`, local changelog parsing, and assumes checked-in package layout matches the declared package names.

Risks/study notes: `distutils` is legacy. `download_url` is hard-coded to a commit zip and can drift from the derived version.
