# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsSEFrameLowering.cpp

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSEFrameLowering.cpp`
Implements MIPS32/64 prologue/epilogue emission plus a substantial `ExpandPseudo` helper for accumulator and FP pair pseudos, EH-return spills, ISR-specific save/restore logic, stack realignment, CFI emission, callee-save spilling, and scavenger-slot setup. It depends tightly on `MipsFunctionInfo`, `MipsRegisterInfo`, `MipsSEInstrInfo`, ABI queries, and subtarget features; integration role is central frame lowering, and the main risks are numerous ABI/endianness/ISA corner cases, fatal-error guardrails for unsupported interrupt modes, and subtle shared spill-slot use for `BuildPairF64`/`ExtractElementF64` fallback expansion.
