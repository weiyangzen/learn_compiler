# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/streaming-sve-feature.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/streaming-sve-feature.s`
Very small feature probe showing that `+sme` alone still assembles a Neon `add v0.8b, ...`, while `+sme,-neon` rejects it. Its purpose is to pin LLVM’s feature model: streaming mode does not implicitly disable Neon unless Neon is explicitly removed. Risk is semantic confusion because the comment references “targeting streaming mode” broadly, but the actual tested lever is the `-neon` attribute.
