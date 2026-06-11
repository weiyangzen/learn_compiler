# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtx_z.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtx_z.s`
Positive MC regression for `fcvtx z?.s, p?/z, z?.d`. It has three sample encodings and the standard feature/roundtrip checks; integration role is simple but important, since single-width opcodes are easy to regress in tablegen-generated decoder tables.
