# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/extq.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/extq.s`
Positive encoding test for `extq z?.b, z?.b, z?.b, #imm`, with legal `movprfx`, min/mid/max immediates, feature gating, and re-disassembly.

Integration role: exact-byte coverage for the new quad extract form. Study note: the immediate is byte-counted, which explains the `.b`-only restriction seen in diagnostics.
