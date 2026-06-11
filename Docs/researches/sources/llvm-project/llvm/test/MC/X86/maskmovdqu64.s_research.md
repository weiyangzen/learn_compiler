# Research: sources/llvm-project/llvm/test/MC/X86/maskmovdqu64.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/maskmovdqu64.s`
Purpose: 64-bit counterpart showing default no-`addr32` output and explicit `addr32` prefix retention when requested. Important symbols/config: plain and `addr32`-prefixed variants for both SSE and VEX forms. Integration role: validates explicit prefix round-tripping in x86_64; risk is losing or spuriously inventing address-size prefixes.
