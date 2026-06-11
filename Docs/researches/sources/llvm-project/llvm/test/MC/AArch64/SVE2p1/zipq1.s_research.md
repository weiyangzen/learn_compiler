# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/zipq1.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/zipq1.s`
Positive encoding test for `zipq1`, notable because the feature requirement is `+sme2p1` or `+sve2p1` rather than plain `sme2`. It exercises `.b/.h/.s/.d` lanes, disassembly, roundtrip encoding, and feature-disabled `<unknown>` decoding; study note: encodings differ mainly in element-width field and opcode subfield for `q1`.
