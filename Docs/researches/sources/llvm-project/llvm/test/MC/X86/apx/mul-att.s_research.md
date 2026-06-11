# Research: sources/llvm-project/llvm/test/MC/X86/apx/mul-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/mul-att.s`
AT&T regression for unary `mul{b,w,l,q}` under `{evex}` and `{nf}`, covering reg and memory operands with extended-address examples and i386 rejection. It is useful for historically unary ops under APX prefixes, but it does not explore APX explicit-destination spellings.
