# Research: sources/llvm-project/llvm/test/MC/X86/sha512-64-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/sha512-64-att.s`
Purpose: x86_64 AT&T coverage for SHA512 vector instructions with high registers like `%ymm12`. Important symbols: `vsha512msg1/2` and `vsha512rnds2`. Integration role: long-mode register-bank encoding check; risk is VEX prefix register-extension errors.
