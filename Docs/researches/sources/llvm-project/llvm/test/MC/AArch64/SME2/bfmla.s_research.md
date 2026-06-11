# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmla.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmla.s`
Extensive positive coverage for `bfmla` under `+sme-b16b16`, spanning `za.h` destinations with `vgx2`/`vgx4`, plain RHS vectors, indexed lanes, tuple RHS operands, canonical alias spellings, and wraparound tuples, all exercised through encode/disassemble/round-trip and unknown-op checks. It clearly serves as a heavy MC integration matrix; risks are the large repetitive table, several punctuation anomalies in inline binary comments, and the resulting difficulty of manual review.
