# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/ustmopa.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/ustmopa.s`
Positive test for `ustmopa za?.s, {z?.b-z?.b}, z?.b, z?[lane]` with `+sme-tmop`, validating exact encodings, feature gating, objdump round-trip, and unknown decoding when the feature is removed. The chosen cases span low and extreme register numbers, so they expose ZA row, vector-list base, Zm, Zk, and lane-bit packing.
