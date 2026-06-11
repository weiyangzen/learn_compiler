# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p3/luti6.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p3/luti6.s`
Positive encoding test for SME2.3 `luti6` under `+sme2p3`, covering single `z?.b` lookup, consecutive and strided 4-vector halfword destinations, and consecutive/strided 4-vector byte destinations fed by `zt0` or paired vector/lane sources. This is a dense reference file: it shows canonical syntax, exact encodings, feature gating, and the two distinct grouped addressing models used by `luti6`.
