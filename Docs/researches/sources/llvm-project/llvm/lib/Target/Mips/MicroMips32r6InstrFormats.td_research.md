# Research: sources/llvm-project/llvm/lib/Target/Mips/MicroMips32r6InstrFormats.td

Source group: `group-006530-02da008801b9`
Grouped report: `Docs/researches/groups/group-006530-02da008801b9_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MicroMips32r6InstrFormats.td`
- Purpose: defines TableGen encoding-format classes for microMIPS32r6 instructions, mostly at the bitfield/layout level.
- Important symbols/configuration: `MMR6Arch` stamps `Arch = "micromipsr6"` and decoder namespace defaults; `MMDecodeDisambiguatedBy` routes ambiguous encodings to `MicroMipsR6_Ambiguous`; the bulk of the file is reusable format classes for 16-bit and 32-bit encodings (`ARITH_FM_MMR6`, `PCREL19_FM_MMR6`, `POOL32F_*`, DSP/coprocessor/memory forms, etc.).
- Dependencies: depends on preexisting TableGen bases like `MipsR6Inst`, `DecodeDisambiguates`, `FIELD_CMP_COND`; it is consumed by later `.td` files defining actual instructions.
- Integration role: this is the encoding substrate for microMIPS r6 instruction definitions, decoder generation, and assembler/disassembler bit packing.
- Risks/study notes: many encodings are structurally ambiguous and require explicit decoder disambiguation classes; several classes split address/immediate fields into synthetic subfields (`base`, `offset`) that downstream users must match exactly; changes here fan out widely because many instructions reuse the same format class.
