# Research: sources/perfetto/python/perfetto/experimental/slice_breakdown/__init__.py

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/experimental/slice_breakdown/__init__.py`
- Package re-export for experimental slice breakdown helpers.
- Public surface is just `compute_breakdown` and `compute_breakdown_for_startup` imported from `breakdown.py`.
- Integration role: makes the experimental API available from the package root.
- Study note: no logic here; behavior lives entirely in the sibling module.
