# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilerw.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilerw.s`
Positive encoding test for `whilerw` using only `x30, x30` across `.b/.h/.s/.d`. It covers exact encoding bytes, SVE2/SME gating, objdump round-trip, and unknown decoding without SVE2.

Study note: this file reveals that `whilerw` is size-polymorphic in the predicate suffix but fixed to 64-bit scalar operands. Integration role is encoding-table validation for this specialized mnemonic.
