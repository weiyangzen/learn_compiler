# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/urecpe_z.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/urecpe_z.s`
Positive encoding regression for `urecpe z?.s, p?/z, z?.s`. It is a single-width unary integer-ish estimate op, so the file’s role is mostly to ensure the MC tables expose it under the right feature gate.
