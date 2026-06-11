# Research: sources/mold/test/arch-x86_64-reloc-zero.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-reloc-zero.sh`
Regression for a literal `jmp 0` relocation in non-PIE linkage. The output simply needs to link, covering handling of zero/absolute branch targets.
