# Research: sources/llvm-project/llvm/test/MC/X86/avx-vnni-int16-32-att.s

Source group: `group-006966-f2e08ce374cc`
Grouped report: `Docs/researches/groups/group-006966-f2e08ce374cc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx-vnni-int16-32-att.s`
Purpose: 32-bit AT&T-syntax regression for AVX-VNNI-INT16 dot-product instructions. Important symbols are the signed/unsigned and saturating variants `vpdpwsud`, `vpdpwsuds`, `vpdpwusd`, `vpdpwusds`, `vpdpwuud`, and `vpdpwuuds`, each exercised on `xmm` and `ymm` registers plus representative memory forms and displacement extremes. Dependencies/configuration are minimal: `llvm-mc -triple i686-unknown-unknown --show-encoding` with `FileCheck`, implying these mnemonics are expected in the default enabled feature set for this test context. Integration role: validates opcode selection among closely related VNNI-INT16 forms and ensures 32-bit AT&T addressing encodes correctly. Risks/study notes: the dense mnemonic family makes opcode mix-ups easy; study the byte changes between `0xd2` and `0xd3` forms and the prefix-byte differences that encode signedness/width.
