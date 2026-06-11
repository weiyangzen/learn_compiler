# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fdivr.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fdivr.s`
- Positive encoding/disassembly test for predicated `fdivr` across `.h/.s/.d`.
- Uses the same multi-run harness as sibling arithmetic tests, including `movprfx` adjacency and unknown decode checks.
- Study note: opcode differences from `fdiv` are small, so this file is important regression coverage for decoder tables.
