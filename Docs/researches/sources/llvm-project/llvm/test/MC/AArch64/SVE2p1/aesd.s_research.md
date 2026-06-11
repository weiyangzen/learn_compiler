# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesd.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesd.s`
Positive encoding test for `aesd` with 2-vector and 4-vector register lists plus `z?.q[lane]` scalarized source. It depends on `+sve-aes2` and either `+sve2p1` or `+ssve-aes`; checks exact bytes, feature errors, objdump, and re-encoding stability.

Integration role: validates new SVE AES instruction encodings and their extension interactions. Risk/study note: the feature string matrix is subtle here, so this file doubles as documentation of extension composition.
