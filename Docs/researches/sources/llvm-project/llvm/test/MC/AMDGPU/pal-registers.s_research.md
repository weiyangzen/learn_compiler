# Research: sources/llvm-project/llvm/test/MC/AMDGPU/pal-registers.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/pal-registers.s`
Purpose: validates that numeric PAL register keys are pretty-printed with symbolic register names in emitted metadata. Important symbols/configuration: the YAML `.registers` map enumerates a very large set of PAL/SPIs/compute registers, and `CHECK` lines expect name expansion like `0x2c0a (SPI_SHADER_PGM_RSRC1_PS)`. Dependencies/integration: exercises PAL metadata register-name lookup tables rather than instruction encoding. Risks/study notes: this is essentially a dictionary-coverage test for PAL register naming; it is high maintenance if register databases change, but valuable for metadata readability regressions.
