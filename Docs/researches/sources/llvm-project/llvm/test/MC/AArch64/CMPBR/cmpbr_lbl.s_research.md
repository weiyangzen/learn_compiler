# Research: sources/llvm-project/llvm/test/MC/AArch64/CMPBR/cmpbr_lbl.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/CMPBR/cmpbr_lbl.s`
Purpose: relocation/fixup test for label operands in `cmpbr` instructions. Important symbol `lbl` sits at offset 4 after an initial `nop`, and every instruction checks `fixup_aarch64_pcrel_branch9` plus encoding/disassembly/unknown-feature behavior. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `FileCheck`. Risks/study notes: useful for separating immediate-encoded forms from branch-fixup forms in the assembler.
