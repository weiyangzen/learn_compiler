# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreInstrFormats.td

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreInstrFormats.td`
Defines the TableGen instruction-format hierarchy for XCore encodings.

`InstXCore` establishes common fields (`Inst`, namespace, asm string, pattern, size). Derived classes model compact and long forms (`_F3R`, `_FL3R`, `_F2RUS`, `_FRU6`, `_FLU10`, `_FL5R`, `_FL6R`, etc.), assign specific bit slices, and attach custom `DecoderMethod` names that must match the hand-written disassembler helpers.

Integration role: this is the encoding schema that drives instruction generation, assembly writing, and disassembly table generation. Risks/study notes: many formats encode operand-role conventions such as source/destination duplication in the format class itself (`SrcDst` variants), so semantic operand ordering is partly embedded in these format definitions rather than only in instruction records.
