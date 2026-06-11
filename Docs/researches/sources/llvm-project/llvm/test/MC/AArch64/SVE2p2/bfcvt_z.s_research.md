# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/bfcvt_z.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/bfcvt_z.s`
Positive test for predicated `bfcvt z?.h, p?/z, z?.s`, gated by `+sve2p2` or `+sme2p2`. It validates three encodings, feature-disabled `<unknown>` decoding, and roundtrip re-encoding; study note: this file shows the restricted-predicate `/z` unary-conversion pattern reused across many SVE2p2 conversion tests.
