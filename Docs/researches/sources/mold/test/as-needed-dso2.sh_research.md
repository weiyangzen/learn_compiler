# Research: sources/mold/test/as-needed-dso2.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/as-needed-dso2.sh`
Longer transitive-as-needed scenario across `libfoo`, `libbar`, and `libbaz`. Only the directly needed `libbaz` should remain in `DT_NEEDED`, proving unreferenced intermediates are pruned.
