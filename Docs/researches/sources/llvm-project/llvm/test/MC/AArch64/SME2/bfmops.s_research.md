# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmops.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmops.s`
Positive encoding coverage for `bfmops` under `+sme-b16b16`. The file verifies the subtract outer-product opcode encodings, tile/predicate/source operand printing, and round-trip assembly/disassembly. Dependencies are the usual MC/object/disassembler chain with feature gating and unknown-decoder checks. Study note: it is the direct opcode sibling of `bfmopa.s`; comparing byte patterns shows the operation bit changes without changing operand class structure.
