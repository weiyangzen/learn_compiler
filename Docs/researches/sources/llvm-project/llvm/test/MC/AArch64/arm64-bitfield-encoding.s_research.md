# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-bitfield-encoding.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-bitfield-encoding.s`
- Purpose: verifies encoding and canonical alias printing for bitfield and extract-immediate instructions.
- Important symbols/configuration: `foo:` covers `bfm/sbfm/ubfm` plus alias forms `bfxil/sbfx/ubfx/sbfiz/ubfiz/lsl`, and `extr`.
- Dependencies/integration role: exercises alias-selection logic and bitfield immediate interpretation in the MC layer.
- Risks: aliases can obscure the underlying opcode under test; only a few immediates are sampled.
- Study notes: good reference for how LLVM prefers human-facing aliases over raw `*bfm` mnemonics when immediates match recognizable patterns.
