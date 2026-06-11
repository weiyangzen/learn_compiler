# Research: sources/llvm-project/llvm/test/MC/X86/sm4-evex-64-intel.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/sm4-evex-64-intel.s`
Purpose: Intel-syntax counterpart of the 64-bit EVEX SM4 tests, with `zmm22/ymm22/xmm22` destinations and high-register memory/index cases. Integration role: syntax parity for the most register-dense SM4 forms; risk is operand-order or memory-size rendering drift for EVEX instructions.
