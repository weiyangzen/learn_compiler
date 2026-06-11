# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frintm.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frintm.s`
Purpose: positive encode/decode coverage for predicated `frintm` with MOVPRFX compatibility. Important configuration: standard SVE/SME/unknown toolchain checks. Integration role: preserves opcode and pretty-printer behavior for this rounding mode. Risks/study notes: byte deltas versus sibling `frint*` files are the key study point.
