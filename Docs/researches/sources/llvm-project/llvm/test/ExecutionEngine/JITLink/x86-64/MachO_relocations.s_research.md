# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_relocations.s`
Purpose: comprehensive Mach-O x86-64 relocation suite. It covers common symbols, local/external branches, GOTPCREL loads and compare-addend cases, external call stubs, signed relocations, unsigned absolute relocations, subtractor relocations in multiple symbolic forms including `alt_entry`, GOT data relocations, no-dead-strip sections/symbols, zerofill, and section alignment. Dependencies are slab placement and absolute externals; integration role is broad end-to-end relocation coverage for Mach-O graph building, stub/GOT synthesis, subtraction expressions, and dead-strip rules. Risk: dense, highly layout-sensitive, and the most important study target in this subset for Mach-O relocation behavior.
