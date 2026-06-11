# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sm4e.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sm4e.s`
Purpose: positive encode/decode coverage for `sm4e z*.s, z*.s, z*.s` under `+sve2-sm4`, with rejection without SM4 support or with plain SME. Integration role is feature-gating regression coverage for SVE SM4 crypto support. Study note: the required-feature diagnostic uses `sve-sm4`, not generic SVE2.
