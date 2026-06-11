# Research: sources/llvm-project/llvm/utils/UpdateTestChecks/isel.py

Source group: `group-007285-6bc757bb6d76`
Grouped report: `Docs/researches/groups/group-007285-6bc757bb6d76_research.md`

## `sources/llvm-project/llvm/utils/UpdateTestChecks/isel.py`
Thin SelectionDAG-isel specialization for UpdateTestChecks. It defines one default regex (`ISEL_FUNCTION_DEFAULT_RE`) for debug dumps, one scrubber, an empty target-handler map that always falls back to the default, and a wrapper `add_checks()` that reuses the generic emitter in `common.py`.

The integration role is “plug this output format into the common framework.” The obvious risk is fragility to debug-text changes, especially the hardcoded `%bb.0` and terminating “Total amount of phi nodes” marker.
