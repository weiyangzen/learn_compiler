# Research: sources/llvm-project/llvm/test/MC/X86/sha512-32-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/sha512-32-att.s`
Purpose: AT&T 32-bit encoding coverage for `vsha512msg1`, `vsha512msg2`, and `vsha512rnds2`. Important symbols: `xmm`/`ymm` operand mixes showing distinct opcode-map usage. Integration role: ensures SHA512 instruction-table coverage in i686; risk is operand-type mismatches or mnemonic omission.
