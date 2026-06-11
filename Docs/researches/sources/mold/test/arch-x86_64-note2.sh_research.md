# Research: sources/mold/test/arch-x86_64-note2.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-note2.sh`
Smaller PT_NOTE ordering regression. Three alloc note sections with differing alignments must appear in the segment as `.note.a .note.c .note.b`, confirming the decreasing-alignment sort rule.
