# Research: sources/mold/test/arch-x86_64-gnu-linkonce.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-gnu-linkonce.sh`
Regression for old-style `.gnu.linkonce` vs COMDAT dedup. Linking a GNU linkonce thunk and a COMDAT text thunk with the same global name should keep the COMDAT/`puts@PLT` definition. This targets section deduplication and symbol resolution ordering.
