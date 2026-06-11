# Research: sources/llvm-project/llvm/test/MC/AArch64/udf.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/udf.s`
Purpose: positive encoding test for AArch64 `udf` with boundary immediates.
Important symbols/configuration: `udf 0`, `513`, `65535`.
Dependencies/integration: instruction parser and immediate field encoding.
Risks/study notes: this defines the accepted range ceiling used by the paired negative test.
