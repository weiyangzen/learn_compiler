# Research: sources/llvm-project/llvm/test/MC/AArch64/CMPBR/cmpbr.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/CMPBR/cmpbr.s`
Purpose: positive encoding/disassembly test for `cmpbr`. Important symbols are the instruction families themselves, covering register and immediate forms across `cbgt/cbge/cbhi/cbhs/cbeq/cbne/cblt/cblo`, plus halfword and byte variants `cbh*`/`cbb*`; each case checks encoding, pretty-printed disassembly, gating error without `+cmpbr`, and unknown decoding when the feature is off. Dependencies/integration: `llvm-mc`, `llvm-objdump`, and feature toggling via `-mattr`. Risks/study notes: this is the main opcode map for the extension.
