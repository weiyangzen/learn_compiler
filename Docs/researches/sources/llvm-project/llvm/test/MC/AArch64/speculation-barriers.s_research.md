# Research: sources/llvm-project/llvm/test/MC/AArch64/speculation-barriers.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/speculation-barriers.s`
Purpose: positive encoding test for speculation barrier instructions `csdb`, `ssbb`, and `pssbb`.
Important symbols/configuration: plain `llvm-mc -show-encoding`.
Dependencies/integration: straightforward instruction table/encoding coverage.
Risks/study notes: minimal file, but these are architecturally sensitive opcodes whose encodings must not drift.
