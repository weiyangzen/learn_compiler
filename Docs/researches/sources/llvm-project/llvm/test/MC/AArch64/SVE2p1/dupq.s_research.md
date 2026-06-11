# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/dupq.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/dupq.s`
Positive encoding file for `dupq` across `.b/.h/.s/.d` with representative lane indices. It depends on `+sve2p1` or `+sme2p1`, validates exact bytes, unknown decoding without support, and re-disassembly.

Integration role: MC encoding coverage for quad-lane duplication. Study note: lane count shrinks with element size because the source is conceptually one 128-bit quad.
