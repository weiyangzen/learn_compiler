# Research: sources/llvm-project/llvm/test/MC/X86/prefetchrst2-intel-32.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/prefetchrst2-intel-32.s`
Purpose: Intel-syntax 32-bit `prefetchrst2` coverage mirroring the AT&T cases. Important forms: `byte ptr [esp + 8*esi + 268435456]`, `[2*ebp - 32]`, `[edx - 128]`. Integration role: syntax-parity and memory-printer stability; risk is Intel operand-size requirement regressions.
