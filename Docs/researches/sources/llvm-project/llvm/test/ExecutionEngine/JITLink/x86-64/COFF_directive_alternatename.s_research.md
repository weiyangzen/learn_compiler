# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_directive_alternatename.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_directive_alternatename.s`
Purpose: success test for COFF `.drectve` `/alternatename:foo=foo_def`. `main` calls unresolved `foo`, but the directive aliases it to local `foo_def`, allowing successful linking. Integration role: validates parsing and applying linker directives embedded in sections. Risk: no explicit value check, only successful resolution.
