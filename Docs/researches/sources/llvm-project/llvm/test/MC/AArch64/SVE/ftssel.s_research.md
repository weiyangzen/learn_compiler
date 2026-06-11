# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ftssel.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ftssel.s`
Purpose: positive encode/decode tests for `ftssel` on `.h/.s/.d`. Important configuration again treats it as `sve`-only, not accepted with `+sme`. Integration role: opcode/printer regression guard for this specialized FP instruction. Risks/study notes: unlike many neighboring files, encodings live under `0x04...` rather than `0x65...`, so this is a useful decode-table boundary marker.
