# Research: sources/llvm-project/llvm/test/MC/X86/sm3-att-64.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/sm3-att-64.s`
Purpose: x86_64 AT&T counterpart for SM3 instructions, including RIP-relative addressing and high registers `%xmm12/%xmm13`. Important symbols: repeated boundary displacements `2032/-2048` and indexed forms with `%r8/%r14`. Integration role: long-mode register and RIP-relative encoding coverage; risk is VEX prefix extension bugs.
