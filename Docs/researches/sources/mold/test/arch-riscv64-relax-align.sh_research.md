# Research: sources/mold/test/arch-riscv64-relax-align.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-riscv64-relax-align.sh`
Ensures RISC-V relaxation/shrinking preserves `.p2align 5` semantics. Two aligned symbols must remain 32-byte aligned and 32 bytes apart after linking, so relaxation must account for alignment padding correctly.
