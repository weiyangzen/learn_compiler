# Research: sources/mold/test/arch-s390x-got.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-s390x-got.sh`
Checks s390x-specific GOT rule that `GOT[0]` points to `_DYNAMIC`. The executable compares `_DYNAMIC` with a symbol alias to `_GLOBAL_OFFSET_TABLE_`; this covers architecture ABI initialization of GOT contents.
