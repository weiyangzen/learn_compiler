# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-branch-fixup.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-branch-fixup.s`
- Purpose: relocation-kind test for microMIPS branch fixups in assembly output and ELF relocations.
- Key config: checks `-show-encoding` fixup comments and `llvm-readobj -r` relocation tables.
- Important symbols: `fixup_MICROMIPS_PC7_S1`, `PC10_S1`, `PC16_S1`; label `bar`; mix of 16-bit and 32-bit branch forms.
- Integration role: ensures assembler chooses correct relocation/fixup kinds per branch encoding width.
- Risks/study notes: some branches expect 16-bit nops, others 32-bit inserted nops, so instruction-size context matters.
