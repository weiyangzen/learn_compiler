# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/eon.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/eon.s`
Positive `eon` coverage showing disassembly canonicalizes to `eor` with the complemented immediate, in both “input was complement” and “input was direct” spellings. Integration role: protects aliasing, logical-immediate inversion, and legal unpredicated MOVPRFX sequencing.
