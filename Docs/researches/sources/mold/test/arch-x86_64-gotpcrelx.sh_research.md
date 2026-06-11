# Research: sources/mold/test/arch-x86_64-gotpcrelx.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-gotpcrelx.sh`
Stress test that enormous data objects still allow correct x86-64 GOTPCRELX handling. Runtime must succeed despite multi-gigabyte symbol sizes, covering relocation range/math on huge layouts.
