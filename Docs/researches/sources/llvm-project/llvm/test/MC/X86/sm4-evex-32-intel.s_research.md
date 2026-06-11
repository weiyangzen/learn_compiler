# Research: sources/llvm-project/llvm/test/MC/X86/sm4-evex-32-intel.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/sm4-evex-32-intel.s`
Purpose: Intel-syntax mirror of the 32-bit EVEX SM4 test, preserving `zmm/ymm/xmmword ptr` distinctions and `{evex}` forcing. Integration role: syntax-parity coverage for explicit EVEX forms; risk is Intel parser or printer not retaining forced EVEX decoration.
