# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/COFF_x86_64.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/COFF_x86_64.s`
Purpose: COFF/x86-64 RuntimeDyld suite. It tests `secidx`, RIP-relative load of a literal in discardable `.rdata`, dllimport call/load stubs for function and data, absolute data relocation to `F`, and tolerance for BSS sections. Integration role: core COFF x86-64 relocation and import handling. Risk: exact stub-address checks are implementation-specific.
