# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmls.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmls.s`
Purpose: positive encode/decode tests for `fnmls` across `.h/.s/.d`, including MOVPRFX compatibility. Dependencies: `llvm-mc`, `llvm-objdump`, `FileCheck`. Integration role: locks down opcode selection and printer output for this fused negated multiply-subtract form. Risks/study notes: useful as a byte-level comparator against `fnmla.s` and `fnmsb.s`.
