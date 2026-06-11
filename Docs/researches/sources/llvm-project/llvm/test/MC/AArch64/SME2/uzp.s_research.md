# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/uzp.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uzp.s`
Positive MC tests for SME2 `uzp`, covering two-register destination lists fed by two vectors and four-register list-to-list forms across `.b/.h/.s/.d/.q`. Important symbols are the `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, and `CHECK-UNKNOWN` prefixes, which verify normalized pretty-printing and exact bytes. Integration role is to pin the opcode space and syntax normalization for `uzp`; risk is silent duplication because many lines differ only in register numbers and element suffix.
