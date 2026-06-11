# Research: sources/llvm-project/llvm/test/MC/X86/apx/push2-pop2-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/push2-pop2-att.s`
Tests dual-register stack ops `push2`/`pop2` over a ladder of register pairs from legacy regs through `r31`, checking exact EVEX encodings and operand ordering in AT&T syntax. It is a compact but valuable APX-specific instruction-family regression; risk is no negative-path coverage.
