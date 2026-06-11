# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/uclamp.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/uclamp.s`
Positive test for `uclamp` across `.b/.h/.s/.d` element widths, plus allowed interaction with unpredicated `movprfx`. Standard RUN lines validate encoding, SME gating, `<unknown>` disassembly without SME, and round-trip stability; the `movprfx z23, z27` sequences document the legal fusion pattern that contrasts with the diagnostics file. Integration role is standalone arithmetic/permute coverage within SME’s Z-register instruction subset.
