# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sm4ekey.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sm4ekey.s`
Purpose: positive coverage for `sm4ekey z*.s, z*.s, z*.s` under `+sve2-sm4`, with SVE2-only unknown fallback checks. Integration role is opcode regression coverage for the SM4 key expansion/vector-key instruction. Study note: required feature text again names `sve-sm4`, reinforcing the crypto-extension dependency.
