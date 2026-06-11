# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/feature-sve2p1-implies-sve2.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/feature-sve2p1-implies-sve2.s`
Tiny feature implication test proving `+sve2p1` also enables baseline SVE2 instructions by assembling `cmla` under `+sve2p1` only.

Integration role: feature lattice validation rather than instruction-specific testing. Study note: this guards extension-dependency modeling in the target feature system.
