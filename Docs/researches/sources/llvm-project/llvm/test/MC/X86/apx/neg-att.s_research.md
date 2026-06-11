# Research: sources/llvm-project/llvm/test/MC/X86/apx/neg-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/neg-att.s`
Large AT&T matrix for `neg` across `{evex}`, `{nf}`, unary legacy spellings, and APX explicit-destination forms over reg and memory operands in all scalar sizes. Integration role is strong because it exercises unary-op expansion plus ModRM group `/3`; risk is maintenance brittleness due to the wide exact-byte matrix.
