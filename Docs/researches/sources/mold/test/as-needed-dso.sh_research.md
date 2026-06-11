# Research: sources/mold/test/as-needed-dso.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/as-needed-dso.sh`
Simple `--as-needed` DSO pruning test. `libbar.so` depends on `libfoo.so`; the final executable should record `libbar` but not `libfoo`, because `libfoo` is only needed transitively. This covers reachability-based DSO retention.
