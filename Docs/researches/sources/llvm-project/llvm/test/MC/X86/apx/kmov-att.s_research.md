# Research: sources/llvm-project/llvm/test/MC/X86/apx/kmov-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/kmov-att.s`
Exercises `kmov{b,w,d,q}` in AT&T syntax across k-reg↔k-reg, mem↔k, k↔extended GPR, and APX extended-address forms, with an explicit split between `{evex}`-forced legacy forms and later non-`{evex}` APX forms via `CHECK-NOT: {evex}`. Important details are the size-specific mnemonics, `r16/r17` addressing, and `ERROR-COUNT-24`; this is a good mask-move regression, but printing/encoding checks dominate and semantic breadth is limited.
