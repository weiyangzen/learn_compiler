# Research: sources/llvm-project/llvm/test/MC/AMDGPU/reloc-directive.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/reloc-directive.s`
Purpose: tests `.reloc` directive printing and emitted relocation records for a wide set of AMDGPU relocation names and BFD aliases. Important symbols/configuration: `PRINT` checks textual pretty-printing, while `CHECK` validates relocation table entries like `R_AMDGPU_ABS32_LO`, `R_AMDGPU_GOTPCREL`, `R_AMDGPU_RELATIVE64`, and `BFD_RELOC_*` aliases. Dependencies/integration: spans assembler directive parsing, ELF relocation emission, symbol/addend handling, and relocation-name mapping. Risks/study notes: strong ABI-facing file; it also shows relocations against symbols, symbol+addend, and pure constants.
