# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/COFF_weak_nolibrary_serach_def.yaml

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/COFF_weak_nolibrary_serach_def.yaml`
Purpose: fixture object with a weak external `func` using `IMAGE_WEAK_EXTERN_SEARCH_NOLIBRARY`, plus a function `using_func` that calls it. Integration role: feeds the no-library-search negative test to confirm that this weak-external mode does not implicitly resolve from libraries or export a usable symbol. Study note: the misspelling `serach` is in the filename, not behavior.
