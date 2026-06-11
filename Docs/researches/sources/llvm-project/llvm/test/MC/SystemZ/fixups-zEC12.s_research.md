# Research: sources/llvm-project/llvm/test/MC/SystemZ/fixups-zEC12.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/fixups-zEC12.s`
- Purpose: tests zEC12-specific relocation/fixup generation for newer branch formats `bpp` and `bprp`, including `@PLT` variants.
- Important symbols/configuration: two RUN pipelines, one with `--show-encoding` and one with `llvm-readobj -r`; fixup kinds `FK_390_PC16DBL`, `FK_390_PC12DBL`, `FK_390_PC24DBL`; relocations `R_390_PC16DBL`, `R_390_PLT16DBL`, `R_390_PLT12DBL`, `R_390_PLT24DBL`; symbols `branch`, `target`.
- Dependencies: encoder placeholder emission, fixup-kind selection, relocation lowering, and readobj output.
- Integration role: ABI-relevant test for branch relocation semantics on zEC12-era instructions.
- Risks: narrow to a few relocation suffixes; assumes printed fixup offsets remain stable.
- Study notes: useful for mapping fixup-kind names to ELF relocation names and byte offsets inside the instruction.
