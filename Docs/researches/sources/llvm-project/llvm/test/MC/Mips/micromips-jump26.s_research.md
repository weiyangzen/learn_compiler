# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-jump26.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-jump26.s`
- Purpose: relocation test for `jal` with a microMIPS 26-bit target fixup.
- Important symbols/config: checks textual fixup kind `fixup_MICROMIPS_26_S1` in `-show-encoding` output and ELF relocation `R_MICROMIPS_26_S1` from `llvm-readobj -r`.
- Integration/risk/study notes: small but central for call relocation plumbing; ties assembler-side fixup naming to object writer output.
