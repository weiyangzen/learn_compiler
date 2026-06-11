# Research: sources/llvm-project/llvm/test/MC/LoongArch/Macros/macros-call.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Macros/macros-call.s`
Purpose: validates `call`, `tail`, `call30`, `tail30`, and LA64-only `call36`/`tail36` macros across LoongArch32 and LoongArch64. Important symbols are the `LA64` conditional, `R_LARCH_CALL30`/`CALL36`, and optional `R_LARCH_RELAX`; the test also shows that generic `call`/`tail` choose 30-bit vs 36-bit call sequences by triple. Integration role: protects ABI-sensitive call macro lowering and relocation selection. Risk/study note: this is a happy-path test and does not probe symbol range or bad operand diagnostics.
