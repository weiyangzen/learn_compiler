# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsAnalyzeImmediate.h

Source group: `group-006532-db02c5a3e180`
Grouped report: `Docs/researches/groups/group-006532-db02c5a3e180_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsAnalyzeImmediate.h`
- Purpose: declaration for the immediate-analysis utility.
- Important symbols: `MipsAnalyzeImmediate::Inst`, `InstSeq` (`SmallVector<Inst, 7>`), public `Analyze(uint64_t Imm, unsigned Size, bool LastInstrIsADDiu)`, and private helpers for building/optimizing candidate sequences.
- Dependencies/integration: depends only on `SmallVector` and fixed-width integers in the interface; implementation selects actual MIPS opcodes later. Internal cached state (`Size`, opcode fields, `Insts`) means the object is stateful across calls.
- Risks/study notes: the class returns a reference to internal storage, so callers must not assume thread-safety or long-lived stability across subsequent `Analyze()` calls on the same object.
