# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1h-sve-only.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1h-sve-only.s`
Purpose: positive coverage for SVE-only `ld1h` gather/vector-base forms not legal in streaming SME. Important symbols: scalar+vector `uxtw/sxtw #1`, `z?.d` gather with `lsl/uxtw/sxtw #1`, and vector-base `[z?.s/#62]` or `[z?.d/#62]`. Integration role: guards architecture-mode restrictions on halfword gather forms. Risks/study notes: immediate maxima here encode element-size scaling and are easy to regress.
