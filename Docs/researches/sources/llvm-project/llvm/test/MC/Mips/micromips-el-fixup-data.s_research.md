# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-el-fixup-data.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-el-fixup-data.s`
- Purpose: verifies microMIPS little-endian fixup data is written in microMIPS-specific byte order.
- Key config: assembles object, then disassembles with `llvm-objdump -d`.
- Important symbols: `bnez $9, lab1`, label `lab1`, expected bytes `09 b4 03 00`.
- Integration role: checks relocation/fixup byte layout, not just logical branch target computation.
- Risks/study notes: this is specifically about encoded byte order after fixup application, which differs from naïve little-endian expectations.
