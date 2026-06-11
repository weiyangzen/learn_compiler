# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchLBTInstrFormats.td

Source group: `group-006523-6d5da9b44aef`
Grouped report: `Docs/researches/groups/group-006523-6d5da9b44aef_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchLBTInstrFormats.td`

- Purpose: defines reusable instruction encodings for the LBT extension, especially formats for operations with no explicit destination operand and for SCR/top-pointer specific instructions.
- Important symbols/configuration: `NoDstFmt1R`, `NoDstFmt1RI3/4/5/6`, `NoDstFmt2R`, `NoDstFmt2RI4`, and `NoDstFmt1RI5I4` model instructions that implicitly affect status-like state rather than naming an output register in assembly. `FmtGR2SCR` and `FmtSCR2GR` move between GPRs and `SCR`; `FmtJISCR` encodes a 21-bit shifted jump immediate; `FmtMFTOP`/`FmtMTTOP` encode accesses to the top-pointer-like state.
- Dependencies: built on `LAInst`, `deriveInsnMnemonic<NAME>.ret`, register classes `GPR` and `SCR`, and operand defs like `uimm3/4/5/6/8` and `simm21_lsl2`. The comment explicitly notes omitted `Defs/Uses = [EFLAGS]` because these formats are not currently used for code generation.
- Integration role: this is the encoding layer consumed by `LoongArchLBTInstrInfo.td`. It isolates bitfield placement for LBT-specific operand shapes so instruction records can stay declarative and concise.
- Risks: the “no destination” convention hides implicit architectural side effects from the instruction signature, which is acceptable only if the rest of the backend also treats these ops as non-codegen or specially handled. `FmtJISCR` splits `imm21` across discontinuous bitfields, making it especially sensitive to sign/shift operand-definition correctness.
- Study notes: the fastest way to understand LBT instruction defs is to map each `Fmt*` class to its bit placement comments and then inspect how `LoongArchLBTInstrInfo.td` instantiates them. This file is small but foundational because every LBT opcode here inherits its textual operand order and binary layout from these classes.
