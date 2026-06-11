# Research: sources/mold/test/arch-x86_64-note.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-note.sh`
Covers general NOTE section layout. Multiple alloc note sections with different alignments must appear in a PT_NOTE segment ordered to avoid gaps, while a non-alloc note stays out; this matches `sort_output_sections_regular` commentary.
