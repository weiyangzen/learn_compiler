# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips16InstrFormats.td

Source group: `group-006531-7dfbfbd74aa5`
Grouped report: `Docs/researches/groups/group-006531-7dfbfbd74aa5_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16InstrFormats.td`
- Purpose: TableGen format definitions for Mips16 instruction encodings, including 16-bit base forms and 32-bit `EXTEND` forms.
- Important symbols/configuration: core classes `MipsInst16_Base`, `MipsInst16`, `MipsInst16_32`, `MipsInst16_EXTEND`, `MipsPseudo16`; format families `FI16`, `FRI16`, `FRR16`, `FRRI16`, `FRRR16`, `FSHIFT16`, `FEXT_*`, `FJAL16`, `FI8_SVRS16`.
- Dependencies: used by higher-level Mips16 instruction-definition TD files; all forms default to predicate `InMips16Mode`.
- Integration role: this is the bit-layout vocabulary that concrete Mips16 instruction defs instantiate to produce encodings and assembly behavior.
- Risks: bit slicing is dense and easy to break; there is an inline comment questioning `FI8_MOVR3216` field widths, which is a visible maintenance concern.
- Study notes: map each class name to its wire encoding pattern first; later instruction defs become much easier to read once these format primitives are familiar.
