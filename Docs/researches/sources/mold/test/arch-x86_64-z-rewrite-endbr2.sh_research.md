# Research: sources/mold/test/arch-x86_64-z-rewrite-endbr2.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-z-rewrite-endbr2.sh`
Same rewrite-endbr regression but with functions sharing a section (`-fno-function-sections`). It ensures the optimization still works without per-function section granularity.
