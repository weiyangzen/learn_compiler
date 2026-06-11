# Research: sources/llvm-project/llvm/test/MC/X86/apx/inc-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/inc-att.s`
Covers APX `inc` in AT&T syntax across `{evex}`, `{nf}`, unary historical forms, and explicit-destination APX forms for reg and memory operands in all scalar sizes. The key symbols are `{evex}`, `{nf}`, the two-operand APX spelling like `incq %r9, %r9`, and `ERROR-COUNT-32`; this is a strong regression for unary-op expansion, but brittle because every byte and the i386 error count are locked.
