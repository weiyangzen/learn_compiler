# Research: sources/llvm-project/llvm/unittests/IR/CFGBuilder.h

Source group: `group-007245-c18cda641393`
Grouped report: `Docs/researches/groups/group-007245-c18cda641393_research.md`

## `sources/llvm-project/llvm/unittests/IR/CFGBuilder.h`
- Purpose: declares the CFG test utility and lightweight module/function holder.
- Important symbols: `CFGHolder`, `CFGBuilder::Arc`, `CFGBuilder::ActionKind`, `CFGBuilder::Update`, public methods `getOrAddBlock`, `getNextUpdate`, `applyUpdate`, `dump`.
- Dependencies: forward declarations for IR classes, `StringMap`, `StringRef`, `std::optional`, `std::set`, `std::vector`.
- Integration role: provides a reusable interface for tests that need programmatic CFG mutation sequences rather than handwritten IR text.
- Risks: `Arc::operator<` uses `StringRef` tuple ordering, so referenced names must remain valid for the life of the builder; here they come from stored update/arc data, but that lifetime coupling matters.
- Study notes: comments clarify the intended model: every block terminates in `SwitchInst` or `UnreachableInst`, and blocks persist even when all incoming/outgoing arcs are removed.
