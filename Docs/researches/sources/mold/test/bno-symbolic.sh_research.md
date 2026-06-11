# Research: sources/mold/test/bno-symbolic.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/bno-symbolic.sh`
Regression for `-Bsymbolic` followed by `-Bno-symbolic`. The latter must restore interposable behavior so the executable’s `foo` and `bar` override DSO-local accesses. This validates stateful option precedence.
