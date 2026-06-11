# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/lsl.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lsl.s`
Purpose: positive coverage for all main SVE `lsl` encodings: immediate shifts on `.b/.h/.s/.d`, predicated immediate shifts, predicated register shifts, wide-register source forms (`z?.d` as shift counts), and MOVPRFX-compatible sequences. Study note: this is a good map of destructive vs non-destructive forms; compare opcode families `0x04...` across element widths to learn encoding layout.
