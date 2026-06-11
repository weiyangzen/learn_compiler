# Research: sources/llvm-project/llvm/test/MC/X86/apx/sar-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/sar-att.s`
Large AT&T matrix for arithmetic right shift across immediate, `cl`, and implicit-one counts; `{evex}` and `{nf}`; reg/mem operands; and APX explicit-destination forms, with i386 rejection. It is an important regression for ModRM group `/7` under APX-expanded syntax, but like the rotate tests it is very brittle.
