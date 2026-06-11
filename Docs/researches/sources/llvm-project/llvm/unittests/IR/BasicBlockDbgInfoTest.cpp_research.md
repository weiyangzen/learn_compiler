# Research: sources/llvm-project/llvm/unittests/IR/BasicBlockDbgInfoTest.cpp

Source group: `group-007245-c18cda641393`
Grouped report: `Docs/researches/groups/group-007245-c18cda641393_research.md`

## `sources/llvm-project/llvm/unittests/IR/BasicBlockDbgInfoTest.cpp`
- Purpose: extensive regression and behavioral tests for `BasicBlock` debug-info handling using the newer `DbgMarker`/`DbgRecord`/`DbgVariableRecord` model.
- Important symbols: `parseIR`, `Instruction::hasDbgRecords`, `getDbgRecordRange`, `moveAfter`, `moveBefore`, `moveBeforePreserving`, `splitBasicBlockBefore`, `splitBasicBlock`, `getTrailingDbgRecords`, `splice`, `insertDbgRecordBefore/After`, `getDbgReinsertionPosition`, `reinsertInstInDbgRecords`, iterator head/tail bits.
- Dependencies: LLVM IR debug info APIs, parser, verifier, `IRBuilder`, and many synthetic IR snippets with `llvm.dbg.value` or `#dbg_value`.
- Integration role: this is the main executable specification for how debug records should move when instructions are inserted, removed, spliced, split, or reordered. It protects semantics that older `dbg.value`-based reasoning used to imply.
- Risks: behavior depends on subtle iterator metadata bits and marker ownership; this is high-complexity, regression-sensitive code. The tests are verbose because edge cases are numerous.
- Study notes: the `DbgSpliceTest` fixture is the key reference. It enumerates eight splice cases over head/tail-bit combinations and documents expected transfer/coalescing order of debug records. This file is essential if modifying basic block list/splice logic or debug-info lowering.
