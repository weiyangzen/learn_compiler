# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_file_debug.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_file_debug.s`
Purpose: debug-log test that a COFF file record symbol from `.file` is skipped during graph symbol creation. `main` is trivial; `FileCheck` matches the “Skipping FileRecord symbol” line. Integration role: ensures non-linkable debug records do not become graph symbols. Risk is log-output dependence.
