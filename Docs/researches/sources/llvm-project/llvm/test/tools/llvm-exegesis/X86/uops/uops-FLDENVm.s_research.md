# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-FLDENVm.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-FLDENVm.s`
Purpose: uops smoke test for `FLDENVm` in a multi-opcode request. Important bits: command asks for `FLDENVm,FLDL2E` but check constrains only `FLDENVm`. Dependencies/integration: confirms exegesis handles this x87-related opcode without crashing. Risks/study notes: partial checking leaves room for ancillary benchmark output changes.
