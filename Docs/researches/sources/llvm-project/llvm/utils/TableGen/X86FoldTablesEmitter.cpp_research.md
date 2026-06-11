# Research: sources/llvm-project/llvm/utils/TableGen/X86FoldTablesEmitter.cpp

Source group: `group-007284-803a15dca8ef`
Grouped report: `Docs/researches/groups/group-007284-803a15dca8ef_research.md`

## `sources/llvm-project/llvm/utils/TableGen/X86FoldTablesEmitter.cpp`
Purpose: generates X86 memory-folding tables that relate register-form and memory-form instructions, including broadcast folds and a list of masked instructions that must not fold with the same mask. Important symbols: `X86FoldTablesEmitter`, nested `X86FoldTableEntry`, `updateTables`, `addEntryWithFlags`, `addBroadcastEntry`, `IsMatch`, `ManualMapSet`, `NoFoldSet`, and the per-slot tables `Table0..Table4`, `Table2Addr`, `BroadcastTable*`; deps include `CodeGenInstruction`, `CodeGenTarget`, `X86RecognizableInstr`, `X86FoldTablesUtils`, and the `.def` file data. Integration/risk/study notes: matching is mostly structural on encoding/form/operand shapes with manual overrides for hard cases, and the generated flags control reverse/forward folding legality, load/store classification, alignment, and broadcast kind; the logic is correctness-sensitive because bad matches can silently create unsafe unfolds or masking faults, and debug-only `Uses`/`Defs` checks catch only one class of mismatch.
