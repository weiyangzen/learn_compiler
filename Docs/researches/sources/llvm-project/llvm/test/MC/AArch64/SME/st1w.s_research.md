# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/st1w.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1w.s`
Positive assembler test for `st1w` across horizontal and vertical addressing modes. It locks in encoding bytes, alias normalization, SME feature gating, `<unknown>` behavior without SME, and re-disassembly stability. Study note: this file is the 32-bit midpoint of the `st1{h,w,d,q}` family, useful for comparing how lane-offset bounds and address scale track element size.
