# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/partial-reg-update-6.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/partial-reg-update-6.s`
Three-instruction test combining an `imull` into `%ecx` with two folded-load `lzcntw` writes to `%cx`, verifying that each `lzcnt` has a false dependency on the wider register state while its load portion can still start immediately. Important configuration is the mixed register and memory forms plus 2-uOp load decomposition.
