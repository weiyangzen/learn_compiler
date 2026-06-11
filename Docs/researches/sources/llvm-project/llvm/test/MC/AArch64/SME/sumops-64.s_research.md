# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/sumops-64.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sumops-64.s`
Positive test for `sumops` into `za?.d` under `+sme-i16i64`. It locks the 64-bit encodings, disassembly spelling, feature gate, and unknown fallback when SME is missing. Integration role is the 16-bit-source/64-bit-destination sibling of `sumops-32.s`.
