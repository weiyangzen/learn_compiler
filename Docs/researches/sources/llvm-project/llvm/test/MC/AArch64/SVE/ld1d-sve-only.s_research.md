# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1d-sve-only.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1d-sve-only.s`
Purpose: positive coverage for SVE-only `ld1d` gather/vector-base forms excluded from SME streaming mode. Important symbols: scalar+vector addressing with `lsl/uxtw/sxtw #3` and vector-base `[z?.d,#imm]`. Integration role: architectural-mode boundary test similar to `ld1b-sve-only.s`, but specialized to 64-bit elements. Risks/study notes: these forms are accepted only with `+sve`, so mode-regression bugs surface here first.
