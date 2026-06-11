# Research: sources/llvm-project/llvm/utils/TableGen/X86RecognizableInstr.cpp

Source group: `group-007285-6bc757bb6d76`
Grouped report: `Docs/researches/groups/group-007285-6bc757bb6d76_research.md`

## `sources/llvm-project/llvm/utils/TableGen/X86RecognizableInstr.cpp`
Generates per-instruction X86 disassembler metadata from `CodeGenInstruction` records. The main flow is `processInstr()` → `shouldBeEmitted()` → `emitInstructionSpecifier()` → `emitDecodePath()`, with `RecognizableInstrBase` first extracting record fields like map/opcode/form/prefix/EVEX/VEX flags.

Important logic lives in `insnContext()` and the `*EncodingFromString()` / `typeFromString()` switch tables: they translate TableGen operand names and prefix bits into `InstructionContext`, `OperandType`, and `OperandEncoding`. Dependencies are the X86 disassembler table/filter headers plus `llvm::Record`/`CodeGenInstruction`; main risks are brittle string-based mappings, substring-based 32/64-bit predicate detection, and many `assert`/`llvm_unreachable` failure paths if TableGen enums or operand spellings drift.
