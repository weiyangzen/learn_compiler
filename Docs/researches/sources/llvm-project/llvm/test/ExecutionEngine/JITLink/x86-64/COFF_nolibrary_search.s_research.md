# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_nolibrary_search.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_nolibrary_search.s`
Purpose: verifies that a weak external with `IMAGE_WEAK_EXTERN_SEARCH_NOLIBRARY` does not cause export/resolution of `func`. The YAML input defines weak external `func` with that characteristic; `main` calls `func` and link must fail. Integration role: tests COFF weak-external policy handling. Risk: only presence/absence of symbol resolution is checked.
