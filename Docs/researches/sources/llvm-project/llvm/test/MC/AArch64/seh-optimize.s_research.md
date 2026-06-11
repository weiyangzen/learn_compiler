# Research: sources/llvm-project/llvm/test/MC/AArch64/seh-optimize.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/seh-optimize.s`
Purpose: validates optimization/remapping of generic SEH directives into more compact Windows unwind opcodes.
Important symbols/configuration: function `func` uses many save forms, `save_next`, FP setup variants, and a non-optimized FP save case called out in comments.
Dependencies/integration: tests MC’s normalization layer from source directives to encoded unwind bytecode, not just one-to-one directive emission.
Risks/study notes: comments document intentional non-optimization for `d10/d11` to avoid unwinder bugs; that is a compatibility constraint, not just an implementation detail.
