# Research: sources/mold/test/arch-x86_64-reloc-overflow.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-reloc-overflow.sh`
Negative test for 16-bit relocation overflow against `foo`. Link must fail with `R_X86_64_16 against foo out of range`, covering strict overflow diagnostics.
