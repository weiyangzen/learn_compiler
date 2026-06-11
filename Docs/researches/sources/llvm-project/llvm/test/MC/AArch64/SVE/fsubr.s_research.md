# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fsubr.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fsubr.s`
Purpose: positive encode/decode tests for `fsubr` immediate and vector forms, with MOVPRFX compatibility on predicated cases. Important configuration and check structure mirror `fsub.s`. Integration role: guards reversed-subtract opcode bytes and printer output. Risks/study notes: again, immediate normalization and MOVPRFX distinctions are the main semantics to preserve.
