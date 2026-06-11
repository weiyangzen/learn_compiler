# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_directive_include.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_directive_include.s`
Purpose: tests `/include:foo` handling by ensuring the included-but-undefined symbol survives dead stripping and produces a not-found error. `main` itself does nothing. Integration role: validates that `.drectve` include requests influence symbol liveness. Study note: this is about symbol retention, not resolution success.
