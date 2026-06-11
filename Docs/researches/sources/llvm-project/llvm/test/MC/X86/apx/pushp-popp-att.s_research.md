# Research: sources/llvm-project/llvm/test/MC/X86/apx/pushp-popp-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/pushp-popp-att.s`
Tests single-register `pushp`/`popp` in AT&T syntax across legacy regs, `r15`, and `r16`, and contrasts APX-prefixed `pushp/popp` with ordinary `pushq/popq` on `r16`; i386 is rejected. This is a concise study file for the `0xd5` prefix space and stack-op differentiation.
