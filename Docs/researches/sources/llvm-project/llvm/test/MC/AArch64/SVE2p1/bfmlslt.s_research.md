# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmlslt.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmlslt.s`
Positive encoding test for `bfmlslt`, again covering full-vector and indexed-lane forms with feature gating under `+sve2p1` or `+sme2`.

Integration role: MC encoding regression test for widening BF16 long-top operations. Study note: comparing `bfmlslb.s` and `bfmlslt.s` exposes the opcode bit that selects bottom vs top half.
