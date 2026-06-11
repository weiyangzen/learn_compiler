# Research: sources/llvm-project/llvm/utils/TableGen/X86DisassemblerTables.h

Source group: `group-007284-803a15dca8ef`
Grouped report: `Docs/researches/groups/group-007284-803a15dca8ef_research.md`

## `sources/llvm-project/llvm/utils/TableGen/X86DisassemblerTables.h`
Purpose: declares `DisassemblerTables`, the mutable builder/serializer for generated X86 decode tables. Important symbols/config: twelve `ContextDecision` maps for opcode spaces, deduplicated `ModRMTable`, `InstructionSpecifiers`, conflict tracking, and the public `emit`, `setTableFields`, `specForUID`, `hasConflicts`; deps are `X86DisassemblerShared.h`, decoder-common enums, STL containers, and `raw_ostream`. Integration/risk/study notes: the header documents the emitted table formats in detail, which is useful for understanding the `.cpp`; note the API mutates internal tables incrementally and exposes only minimal safety checks beyond `hasConflicts()`.
