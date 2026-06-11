# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-ADD_F32m.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-ADD_F32m.s`
Purpose: uops-mode check for FP memory opcodes that require FP control-word setup. Important bits: benchmark YAML must mention `ADD_F32m` and include `FPCW` in register initial values. Dependencies/integration: validates floating-point environment initialization in uops mode. Risks/study notes: targeted at setup state, not instruction count.
