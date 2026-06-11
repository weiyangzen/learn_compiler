# Research: sources/mold/test/bsymbolic.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/bsymbolic.sh`
Baseline `-Bsymbolic` test: a DSO’s internal `foo` reference should resolve to its own definition, not the executable’s override. This covers default local-binding behavior for all symbols.
