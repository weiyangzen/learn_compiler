# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/utmopa.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/utmopa.s`
Positive MC test for `utmopa` with halfword and byte forms under `+sme-tmop`; the two opcode groups are kept in one file to show their encoding relationship while reusing the same `RUN` harness. Study note: the encoded bytes differ mainly in the element-width/opcode field, while ZA/list/Zm/Zk/lane placement stays comparable.
