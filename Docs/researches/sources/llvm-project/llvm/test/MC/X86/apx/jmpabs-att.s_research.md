# Research: sources/llvm-project/llvm/test/MC/X86/apx/jmpabs-att.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/jmpabs-att.s`
Verifies `jmpabs` immediate encoding in AT&T syntax using two 64-bit constants and the APX/REX2-like `0xd5` prefix space, with i386 rejection. It integrates as a direct binary-encoding guard for absolute-immediate jump support; risk is that it does not cover relocations, sign edge cases, or symbol operands.
