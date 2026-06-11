# Research: sources/llvm-project/llvm/utils/TableGen/X86MnemonicTables.cpp

Source group: `group-007284-803a15dca8ef`
Grouped report: `Docs/researches/groups/group-007284-803a15dca8ef_research.md`

## `sources/llvm-project/llvm/utils/TableGen/X86MnemonicTables.cpp`
Purpose: emits mnemonic classification helpers like `llvm::X86::isADD(unsigned Opcode)` grouped by asm-writer variant mnemonic. Important symbols: `X86MnemonicTablesEmitter::run`, `MnemonicToCGInstrMap`, and the two guarded outputs `GET_X86_MNEMONIC_TABLES_H` / `GET_X86_MNEMONIC_TABLES_CPP`; deps are `CodeGenInstruction`, `CodeGenTarget`, `X86RecognizableInstr`, and TableGen helper emitters. Integration/risk/study notes: it filters to emitted, parsable `X86Inst` records and skips prefix-byte pseudo entries, then generates either a single equality check or a `switch`; simple and low-risk, but the grouping is entirely driven by `getMnemonic(..., Variant)` so asm-writer mnemonic changes propagate here automatically.
