# Research: sources/llvm-project/llvm/lib/Target/Mips/MicroMips32r6InstrInfo.td

Source group: `group-006530-02da008801b9`
Grouped report: `Docs/researches/groups/group-006530-02da008801b9_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MicroMips32r6InstrInfo.td`
- Purpose: defines concrete microMIPS32r6 instructions, operands, aliases, pseudo-instructions, selection patterns, and metadata for asm/parser/isel/disassembly.
- Important symbols/configuration: custom branch operand types (`brtarget21_mm`, `brtarget26_mm`, `brtargetr6`, `brtarget_lsl2_mm`); paired `_ENC` encoding classes and `_DESC` semantic/assembly-description classes; massive final `def` block binding encoding + description + ISA predicates like `ISA_MICROMIPS32R6`, `R6MMR6Rel`, `StdMMR6Rel`; numerous aliases (`nop`, `jal`, `rdhwr`, immediate logic shorthands).
- Dependencies: builds directly on `MicroMips32r6InstrFormats.td` plus many preexisting MIPS TableGen abstractions (`ArithLogicR`, `BRANCH_DESC_BASE`, `HARDFLOAT`, `MipsPat`, `PseudoSE`, register operands, DAG ops).
- Integration role: central source of truth for generated microMIPS r6 assembler, disassembler, instruction selection patterns, and opcode metadata.
- Risks/study notes: encoding/description pairing is manual and repetitive, so drift is a maintenance hazard; many branches rely on `DecodeDisambiguates` or `MMDecodeDisambiguatedBy`; several instructions annotate side effects, delay-slot behavior, RA defs, or FCR31 usage, all of which affect codegen correctness; comments call out known spec tension, e.g. `SSNOP_MMR6` should be rejected for strict R6 assemblers but is still defined.
