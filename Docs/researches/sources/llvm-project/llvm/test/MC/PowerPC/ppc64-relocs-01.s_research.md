# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-relocs-01.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-relocs-01.s`
Purpose: verifies classic ELFv1 PPC64 relocation emission involving `.opd`, `.toc`, and text references. Important symbols are `access_int64`, `.L.access_int64`, `.LC1`, `number64`, and external `sin`; important sections are `.opd`, `.toc`, `.text`, and `.data`. Integration role: checks ABI-specific function descriptor and TOC relocation generation (`R_PPC64_ADDR64`, `R_PPC64_TOC`, `R_PPC64_TOC16_DS`, `R_PPC64_REL24`). Risk/study note: `.opd` is ABI-sensitive legacy behavior, so this file is a compact reference for ELFv1 function descriptors.
