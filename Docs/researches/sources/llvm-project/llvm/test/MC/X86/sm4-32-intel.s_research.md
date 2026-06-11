# Research: sources/llvm-project/llvm/test/MC/X86/sm4-32-intel.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/sm4-32-intel.s`
Purpose: Intel-syntax mirror for 32-bit SM4 `vsm4key4/vsm4rnds4` across `ymm` and `xmm`. Important config: explicit `ymmword/xmmword ptr` memory sizes. Integration role: syntax parity plus tuple-size rendering; risk is size mismatch between mnemonic width and memory annotation.
