# Research: sources/llvm-project/llvm/test/MC/X86/apx/rex2-format-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/rex2-format-att.s`
Systematic survey of REX2 behavior across many LLVM encoding-format families (`AddRegFrm`, `MRMSrcReg`, `MRMSrcMem`, `MRMDestMem`, `MRMXmCC`, ModRM group encodings, etc.) using representative instructions like `mov`, `cmovll`, `imul`, `nopl`, `sete`, `inc`, `mul`, and `idiv`. The section labels are themselves important study aids because they correspond to encoder shape classes; risk is extreme brittleness to format-level refactors.
