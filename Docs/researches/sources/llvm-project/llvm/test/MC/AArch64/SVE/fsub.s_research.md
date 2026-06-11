# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fsub.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fsub.s`
Purpose: positive encode/decode coverage for `fsub` immediate, predicated vector, and unpredicated vector forms, including legal MOVPRFX pairings for predicated variants. Important symbols: immediate normalization (`0.500...` -> `0.5`, `1.000...` -> `1.0`), feature gating, unknown-disassembly checks. Integration role: major regression suite for FP subtract syntax diversity. Risks/study notes: the file mixes forms with different MOVPRFX legality rules; that separation matters when debugging failures.
