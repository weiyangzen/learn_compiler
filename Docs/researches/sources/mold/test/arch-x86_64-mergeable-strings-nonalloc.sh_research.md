# Research: sources/mold/test/arch-x86_64-mergeable-strings-nonalloc.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-mergeable-strings-nonalloc.sh`
Non-ALLOC mergeable-string regression. Two pointers encoded as `.L1-1` and `.L2-1` in `.foo` must resolve correctly after `.bar` string merging, proving mold handles offsets in debug/nonalloc mergeable sections.
