# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st2w.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2w.s`
Positive encode/decode test for `st2w`, with register-offset `lsl #2`, plain base, and `mul vl` addressing. It anchors exact encodings and canonical range syntax `{ zN.s - zM.s }`, making it part of the MC encoder/disassembler regression net for structured word stores.
