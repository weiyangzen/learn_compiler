# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsAnalyzeImmediate.cpp

Source group: `group-006532-db02c5a3e180`
Grouped report: `Docs/researches/groups/group-006532-db02c5a3e180_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsAnalyzeImmediate.cpp`
- Purpose: computes short instruction sequences for materializing integer immediates on MIPS32 or MIPS64.
- Important symbols: `Inst` stores `(Opc, ImmOpnd)`; recursive builders `GetInstSeqLsADDiu`, `GetInstSeqLsORi`, `GetInstSeqLsSLL`, `GetInstSeqLs`; optimizer `ReplaceADDiuSLLWithLUi`; chooser `GetShortestSeq`; public entrypoint `Analyze`.
- Algorithm: recursively decomposes an immediate into higher-part materialization plus a final `ADDiu`, `ORi`, or shift. It masks to target width, special-cases zero, prefers a single `ADDiu` for <=16-bit remainders, uses shifting when low 16 bits are clear, and optionally explores both `ADDiu` and `ORi` terminal forms when bit 15 is set.
- Integration: opcode fields are bound in `Analyze()` depending on `Size` (`ADDiu`/`DADDiu`, `ORi`/`ORi64`, `SLL`/`DSLL`, `LUi`/`LUi64`). This is backend utility logic likely reused by instruction selection / frame-index repair / constant loading helpers elsewhere.
- Risks: `Analyze()` uses bitwise `|` in `if (LastInstrIsADDiu | !Imm)`; with booleans it still works but is non-idiomatic and removes short-circuiting. The algorithm assumes sequence length <= 7 and asserts it after optimization. `GetShortestSeq()` assumes `SeqLs` becomes non-empty; that depends on preceding recursion invariants.
