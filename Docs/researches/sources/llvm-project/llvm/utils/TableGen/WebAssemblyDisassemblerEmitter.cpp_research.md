# Research: sources/llvm-project/llvm/utils/TableGen/WebAssemblyDisassemblerEmitter.cpp

Source group: `group-007284-803a15dca8ef`
Grouped report: `Docs/researches/groups/group-007284-803a15dca8ef_research.md`

## `sources/llvm-project/llvm/utils/TableGen/WebAssemblyDisassemblerEmitter.cpp`
Purpose: emits static WebAssembly disassembler tables keyed by opcode prefix and opcode byte, plus a shared operand-type table. Important symbols: `emitWebAssemblyDisassemblerTables`, `WebAssemblyInstructionTableSize`, generated `EntryType`, `WebAssemblyInstruction`, per-prefix `InstructionTable*`, `OperandTable`, and `PrefixTable`; deps are `CodeGenInstruction`, `Record`/`BitsInit`, and LLVM ADT iteration helpers. Integration/risk/study notes: it picks one canonical instruction per opcode slot using `IsCanonical` then shortest-name fallback, filters to `StackBased` instructions, and deduplicates operand sequences via `std::search`; correctness depends on TableGen opcode encoding shape and canonical markings, and the generated tables assume prefix fanout fits the simple 256-entry model.
