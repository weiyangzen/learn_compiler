# Research: sources/llvm-project/llvm/test/MC/X86/sm3-intel-32.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/sm3-intel-32.s`
Purpose: Intel-syntax mirror for 32-bit SM3 coverage. Important config: memory operands are explicit `xmmword ptr` and immediate is last. Integration role: dialect parity for complex ternary instructions; risk is operand-order or size-keyword regressions.
