# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ftmad.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ftmad.s`
Purpose: positive encode/decode tests for `ftmad` on `.h/.s/.d` and legal unpredicated MOVPRFX compatibility. Important configuration differs slightly: instruction requires `sve` only, not `sme`, and objdump uses `--no-print-imm-hex`. Integration role: guards a SVE-only instruction with tied operands and small immediate encoding. Risks/study notes: the absence of `+sme` acceptance is a key architectural distinction.
