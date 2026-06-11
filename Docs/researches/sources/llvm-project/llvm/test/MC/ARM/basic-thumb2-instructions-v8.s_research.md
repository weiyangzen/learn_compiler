# Research: sources/llvm-project/llvm/test/MC/ARM/basic-thumb2-instructions-v8.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/basic-thumb2-instructions-v8.s`
- Purpose: verifies ARMv8-only T32 encodings and diagnostics against `thumbv8` versus rejection on `thumbv7`.
- Important symbols/config: `RUN` lines compare `CHECK-V8` success with `CHECK-V7` failures for `hlt`, `dcps1/2/3`, ARMv8 barrier operands (`ishld`, `oshld`, `nshld`, `ld`), `sevl`, and ARMv8-only use of `sp` as a general register in some data-processing forms.
- Dependencies/integration: exercises feature gating in the ARM assembler/disassembler and diagnostic ranking for “requires armv8” versus operand-form errors.
- Risks/study notes: useful for studying how the same mnemonic can fail differently on older arches; several checks assert exact multi-line diagnostic text, so wording churn in diagnostics is a maintenance risk.
