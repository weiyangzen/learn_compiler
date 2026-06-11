# Research: sources/llvm-project/llvm/test/MC/X86/prefetchrst2-att-32.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/prefetchrst2-att-32.s`
Purpose: AT&T 32-bit encoding coverage for `prefetchrst2` with absolute, base, base+index, positive, and negative displacements. Important values include `485498096` and `-485498096`. Integration role: checks ModRM/SIB/displacement encoding for the new prefetch opcode; risk is absolute-address encoding mistakes.
