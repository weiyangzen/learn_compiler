# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-VFMADDSS4rm.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-VFMADDSS4rm.s`
Purpose: uops test for an FP memory opcode that requires MXCSR setup. Important bits: YAML must include `VFMADDSS4rm` and `MXCSR` in register initial values. Dependencies/integration: validates SIMD floating-point environment initialization in uops mode. Risks/study notes: parallel to `uops-ADD_F32m.s` but for MXCSR instead of FPCW.
