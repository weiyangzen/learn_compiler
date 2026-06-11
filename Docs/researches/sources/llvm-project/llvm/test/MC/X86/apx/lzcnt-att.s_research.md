# Research: sources/llvm-project/llvm/test/MC/X86/apx/lzcnt-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/lzcnt-att.s`
Checks EVEX and `{nf}` encodings for `lzcnt{w,l,q}` in AT&T syntax over reg-reg and mem-reg forms with extended registers. It integrates as a focused encoder regression for APX-prefixed bit-count instructions; risk is no legacy/non-APX comparison and no rejection coverage.
