# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalt.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqdmlalt.s`
Positive regression for `sqdmlalt` in direct and indexed forms, with bytes, pretty-printing, feature gating, and unknown decode all asserted. Study note: compare its encoding deltas against `sqdmlalb.s` to identify the opcode bit that selects top vs bottom halves.
