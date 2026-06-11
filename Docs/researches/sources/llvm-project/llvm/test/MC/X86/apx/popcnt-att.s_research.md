# Research: sources/llvm-project/llvm/test/MC/X86/apx/popcnt-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/popcnt-att.s`
Focused AT&T test for `popcnt{w,l,q}` under `{evex}` and `{nf}`, covering reg-reg and mem-reg forms with extended registers. It integrates as a clean APX encoder regression for bit-count instructions, though it has no rejection or canonicalization cases.
