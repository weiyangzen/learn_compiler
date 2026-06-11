# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmopa.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmopa.s`
Positive encoding tests for `bfmopa` under `+sme-b16b16`. Important symbols are the ZA half-precision tiles (`za0.h`/`za1.h`), dual masked predicates `pN/m`, and BF16 source vectors; `CHECK-ERROR` verifies missing-feature rejection and `CHECK-UNKNOWN` covers decode fallback with SME2 disabled. Integration-wise, this locks the outer-product encoding table and disassembly spelling. Study note: compared with the matrix-list instructions above, this is a scalar opcode family keyed more by predicate/tile fields than by complex vector-list grouping.
