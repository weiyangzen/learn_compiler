# Research: sources/mold/test/as-needed-weak.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/as-needed-weak.sh`
As-needed behavior with weak undefined references. `libfoo.so` satisfies weak `fn1` and must still be kept, while unrelated `libbar.so` should be dropped when `--as-needed` is active. This maps to unresolved-weak import behavior.
