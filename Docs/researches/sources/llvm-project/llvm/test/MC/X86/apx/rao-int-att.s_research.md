# Research: sources/llvm-project/llvm/test/MC/X86/apx/rao-int-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/rao-int-att.s`
AT&T regression for the RAO-INT mnemonics `aadd`, `aand`, `aor`, and `axor`, all as memory-destination forms in 32-bit and 64-bit widths, with both explicit `{evex}` and APX extended-register/address cases. It is useful because the instruction family is compact and byte differences isolate EVEX class bits; risk is no rejection or alternate-addressing coverage.
