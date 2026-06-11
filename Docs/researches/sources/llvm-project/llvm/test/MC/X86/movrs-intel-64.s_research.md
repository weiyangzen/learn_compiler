# Research: sources/llvm-project/llvm/test/MC/X86/movrs-intel-64.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/movrs-intel-64.s`
Purpose: Intel-syntax scalar `movrs` coverage matching the AT&T file, including EVEX extensions and forced `{evex}` RIP-relative forms. Important symbols: byte/word/dword/qword `ptr` annotations and extended registers like `r16b/r18/r20`. Integration role: syntax-parity and width-inference test for a new scalar family; risk is misparsed memory size keywords or EVEX register numbering issues.
