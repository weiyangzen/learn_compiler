# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_comdat_weak_duplicate.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_comdat_weak_duplicate.s`
Purpose: duplicate-weak-definition acceptance test. Two identical `COFF_comdat_weak_def.yaml` objects plus a caller object are linked, and `show-graphs` must show a single live weak `func` block without duplicate-definition failure. Dependencies are the YAML input objects. Integration role: verifies `IMAGE_COMDAT_SELECT_ANY` coalescing. Risk: graph-address checks are layout-specific but patterned.
