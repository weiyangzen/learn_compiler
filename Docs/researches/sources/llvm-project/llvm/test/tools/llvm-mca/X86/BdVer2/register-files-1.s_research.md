# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/register-files-1.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/register-files-1.s`
Purpose: baseline FPU register-file behavior with a tight self-dependent `vaddps` / `vmulps` loop. Important config is `-dispatch-stats -register-file-stats -instruction-info=false`; the file shows 10 FPU mappings, no RAT stalls, and long waits driven entirely by true dependencies. Integration role is PRF baseline coverage; study note: this is the control case for `register-files-2.s`.
