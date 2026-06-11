# Research: sources/llvm-project/llvm/test/MC/Mips/cfi-encoding.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cfi-encoding.s`
Purpose: checks baseline `.eh_frame` layout differences among O32, N32, and N64. Important symbols/configuration: same trivial function assembled for three ABIs, with N64 changing CIE augmentation payload details and FDE sizing due to 64-bit conventions. Integration role: ABI-sensitive unwind encoding coverage; risk is collapsing N64 to O32/N32 behavior.
