# Research: sources/mold/test/arch-riscv64-symbol-size.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-riscv64-symbol-size.sh`
Confirms relaxation updates function symbol sizes in the output symtab. Input assembler functions are size 10 bytes; relaxed executable functions should become 8 bytes, matching removed instructions. This is a direct regression guard for shrink bookkeeping.
