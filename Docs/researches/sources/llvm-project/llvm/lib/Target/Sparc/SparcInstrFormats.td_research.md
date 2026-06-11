# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrFormats.td

Source group: `group-006587-dfc93624ce23`
Grouped report: `Docs/researches/groups/group-006587-dfc93624ce23_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrFormats.td`
- Purpose: foundational TableGen instruction-format and encoding classes for SPARC.
- Important symbols/configuration: base `InstSP`; format families `F2`, `F3`, `F4`; specialized subclasses for branches, CAS/ASI forms, immediate/register shifts, FP unary/binary/compare encodings, 4-operand instructions, trap encodings, and `AsmPseudoInst`. Bit assignments for `op`, `op2`, `op3`, `opf`, condition fields, annul/predict bits, and operand slots are defined here.
- Dependencies: LLVM TableGen `Instruction` base class and itinerary types; nearly every SPARC `.td` instruction file instantiates these classes.
- Integration role: this is the encoding backbone of the backend. Later instruction definitions rely on it for both binary layout and pattern plumbing.
- Risks: any bug here is systemic because many instructions share the same classes. Special cases like `F3_1_cas_asi` and the different branch encodings show where SPARC’s ISA diverges from simpler regular forms.
- Study notes: when a specific instruction definition is hard to parse, come back here first; it explains which bits belong to opcode, condition, prediction, immediate, ASI, or sub-op fields.
