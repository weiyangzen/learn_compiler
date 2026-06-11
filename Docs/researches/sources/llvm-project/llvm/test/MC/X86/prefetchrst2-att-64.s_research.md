# Research: sources/llvm-project/llvm/test/MC/X86/prefetchrst2-att-64.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/prefetchrst2-att-64.s`
Purpose: 64-bit AT&T coverage for `prefetchrst2`, focusing on absolute disp32 addressing, simple base, and indexed forms with signed byte displacements. Important symbols: `64(%rdx,%rax,4)` and `-64(%rdx,%rax,4)`. Integration role: x86_64 addressing validation for the same opcode; risk is incorrect 64-bit absolute addressing form or SIB construction.
