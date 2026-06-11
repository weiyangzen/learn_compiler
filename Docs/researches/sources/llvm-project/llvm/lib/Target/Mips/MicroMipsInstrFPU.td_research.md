# Research: sources/llvm-project/llvm/lib/Target/Mips/MicroMipsInstrFPU.td

Source group: `group-006530-02da008801b9`
Grouped report: `Docs/researches/groups/group-006530-02da008801b9_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MicroMipsInstrFPU.td`
- Purpose: defines microMIPS floating-point instructions outside the r6-specific file, including arithmetic, conversions, comparisons, loads/stores, conditional moves, fused multiply-add family, and patterns.
- Important symbols/configuration: multiclasses `ADDS_MMM`, `ABSS_MMM`, `C_COND_MM`; split decoder namespaces for 32-bit microMIPS vs FP64 (`"MicroMips"` vs `"MicroMipsFP64"` or `"Mips64"` in some load/store cases); pervasive `mayRaiseFPException` and `Uses = [FCR31]`; separate D32 vs D64 forms reflect the FGR_32/FGR_64 register models.
- Dependencies: builds on generic floating-point TableGen helpers (`ADDS_FT`, `ABSS_FT`, `MFC1_FT`, `C_COND_FT`, pattern multiclasses) and the base microMIPS format classes.
- Integration role: drives generated FPU opcode tables, decoding namespaces, and selection patterns for scalar FP on microMIPS, especially the split between paired-32-bit and full-64-bit register file modes.
- Risks/study notes: decoder namespace switches are easy to overlook and are critical for D32/D64 disambiguation; many instructions are excluded on MIPS32r6 (`ISA_MICROMIPS32_NOT_MIPS32R6`), so the file mixes architecture generations; comments note a workaround for compare instructions hardwiring `$fcc0`.
