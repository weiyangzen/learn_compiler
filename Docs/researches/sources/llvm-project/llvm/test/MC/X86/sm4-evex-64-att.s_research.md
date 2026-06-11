# Research: sources/llvm-project/llvm/test/MC/X86/sm4-evex-64-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/sm4-evex-64-att.s`
Purpose: x86_64 EVEX SM4 coverage across `zmm`, `ymm`, and `xmm` widths with high registers `%zmm22/%zmm23/%zmm24` and RIP-relative memory. Important note: the file intentionally repeats some `vsm4key4` groups, so it also guards duplicate-table stability. Integration role: broad EVEX encoding coverage in long mode; risk is register-bank or tuple-type bugs, especially with high-numbered registers.
