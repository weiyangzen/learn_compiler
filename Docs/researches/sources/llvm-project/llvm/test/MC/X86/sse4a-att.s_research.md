# Research: sources/llvm-project/llvm/test/MC/X86/sse4a-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/sse4a-att.s`
Purpose: encoding smoke tests for SSE4a instructions `extrq`, `insertq`, `movntsd`, and `movntss`. Important symbols: both immediate and register forms of `extrq/insertq`. Integration role: ensures these AMD-specific mnemonics remain mapped correctly; risk is confusion with SSE2/SSE4.1 similarly named operations.
