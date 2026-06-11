# Research: sources/llvm-project/llvm/test/MC/X86/apx/not-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/not-att.s`
AT&T test for `not` over unary EVEX and APX explicit-destination forms on reg and memory operands, with i386 rejection but no `{nf}` cases. It is a focused ModRM group `/2` regression; study note is that it parallels `neg` but with a smaller feature surface.
