# Research: sources/llvm-project/llvm/lib/Target/Mips/MicroMipsDSPInstrFormats.td

Source group: `group-006530-02da008801b9`
Grouped report: `Docs/researches/groups/group-006530-02da008801b9_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MicroMipsDSPInstrFormats.td`
- Purpose: defines TableGen encoding-format classes for microMIPS DSP ASE instructions.
- Important symbols/configuration: `MMDSPInst` sets DSP-specific predicates (`HasDSP`, `InMicroMips`), base opcode string, arch `"mmdsp"`, and decoder namespace `"MicroMips"`; `MMDSPInstAlias` mirrors that for aliases; the remainder are reusable instruction layout classes (`POOL32A_*`, `POOL32S_*`, `POOL32I_*`) covering 2R/3R/accumulator/immediate/shift/memory/branch forms.
- Dependencies: relies on generic MIPS instruction/TableGen bases and DSP predicates already defined elsewhere.
- Integration role: low-level encoding library used by `MicroMipsDSPInstrInfo.td` to build the actual DSP instruction set.
- Risks/study notes: DSP encodings heavily reuse accumulator fields and packed subword immediates, so field naming matters; predicate defaults mean these formats are unusable outside microMIPS+DSP contexts unless a consumer overrides them.
