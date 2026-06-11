# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fsubr-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fsubr-diagnostics.s`
Purpose: negative validation for reverse subtract `fsubr`. Important checks mirror `fsub`: immediate domain restricted to `0.5`/`1.0`, tied operands in predicated vector form, width/predicate constraints. Integration role: ensures reversed-operand arithmetic uses the same parser constraints as plain `fsub`. Risks/study notes: compare against `fsub-diagnostics.s` for parity; differences should mainly be mnemonic-specific.
