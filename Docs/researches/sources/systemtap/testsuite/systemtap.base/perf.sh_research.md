# Research: sources/systemtap/testsuite/systemtap.base/perf.sh

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/perf.sh`
- Shell test that runs an inline SystemTap script twice with different perf counter declaration orders and compares rounded cycle-minus-instruction deltas.
- Important logic: associative array `perfresult`, embedded SystemTap script with `%()` conditionalization, and helper `poly()` to round values.
- Integration role: validates declaration-order independence of perf counter handling.
- Risks/study notes: result check is heuristic and comments admit possible false negatives.
