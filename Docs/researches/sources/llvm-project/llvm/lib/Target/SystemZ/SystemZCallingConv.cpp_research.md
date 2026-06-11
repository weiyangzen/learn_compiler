# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZCallingConv.cpp

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZCallingConv.cpp`
Purpose: defines the concrete GPR/FPR argument register arrays for ELF and XPLINK64 ABIs. Important symbols: `ELFArgGPRs` = `R2D..R6D`, `ELFArgFPRs` = even `F0D..F6D`, `XPLINK64ArgGPRs` = `R1D..R3D`, `XPLINK64ArgFPRs` = even `F0D..F6D`. Dependencies/integration: used by custom CC handlers in `SystemZCallingConv.h` and indirectly by TableGen-generated calling-convention lowering. Risks/study notes: small file but ABI-critical; array ordering defines allocation order.
