# Research: sources/llvm-project/llvm/test/MC/LoongArch/Directives/cfi.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Directives/cfi.s`
Directive test for `.cfi_offset` register-name parsing on LoongArch, including GPR aliases (`fp`) and FP regs (`f10`, `fs0`). The `.ifdef ERR` block intentionally triggers invalid-register diagnostics for bad names and vector regs, integrating as assembler directive parsing coverage rather than instruction coverage. Risk is directive-specific register mapping drift; study the accepted register-number translations.
