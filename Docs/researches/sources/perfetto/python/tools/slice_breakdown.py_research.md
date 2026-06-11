# Research: sources/perfetto/python/tools/slice_breakdown.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/slice_breakdown.py`
Purpose: CLI wrapper around experimental slice breakdown analysis.

Important symbols/configuration: adds the repo `python` dir to `sys.path`, builds a `TraceProcessorConfig`, and dispatches to `compute_breakdown` or `compute_breakdown_for_startup` depending on `--startup-bounds`. It emits CSV to stdout or file via `--out-csv`.

Dependencies/integration: depends on `perfetto.experimental.slice_breakdown` and the normal trace processor API.

Risks/study notes: argument validation is minimal but does reject mixing startup bounds with explicit timestamps.
