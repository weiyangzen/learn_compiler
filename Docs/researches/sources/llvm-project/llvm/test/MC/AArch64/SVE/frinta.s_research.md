# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frinta.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frinta.s`
Purpose: positive coverage for predicated `frinta` on `.h/.s/.d`, including MOVPRFX compatibility. Important symbols: standard RUN matrix and exact bytes per width. Integration role: one member of the rounding-op family, useful for verifying shared decode/printer behavior with variant-specific opcode bits. Risks/study notes: compare against `frinti/m/n/p/x/z` to isolate opcode-field differences.
