# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilegt.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilegt.s`
Encoding/disassembly/feature-gating test for `whilegt`. It exercises `.b/.h/.s/.d`, both `x*` and `w*` scalar forms, verifies exact bytes, and confirms the instruction is unavailable without `+sve2` or `+sme`.

Study note: compare this file with `whilege.s`; the structure is identical and the opcode delta is visible in the low byte. Integration-wise it anchors MC encoding tables and objdump decoding for this specific compare flavor.
