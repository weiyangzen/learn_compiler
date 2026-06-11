# Research: sources/llvm-project/llvm/unittests/IR/BasicBlockTest.cpp

Source group: `group-007245-c18cda641393`
Grouped report: `Docs/researches/groups/group-007245-c18cda641393_research.md`

## `sources/llvm-project/llvm/unittests/IR/BasicBlockTest.cpp`
- Purpose: tests non-debug `BasicBlock` behaviors such as PHI iteration, instruction ordering caches, splice/erase semantics, and value-name discard interactions.
- Important symbols: `BasicBlock::phis()`, `comesBefore`, `isInstrOrderValid`, `invalidateOrders`, `moveBefore`, `splice`, `erase`, and the `InstrOrderInvalidationTest` fixture.
- Dependencies: core IR classes, asm parser, `IRBuilder`, and verifier-adjacent structural assumptions; includes `Intrinsic::donothing` for ordering-cache tests.
- Integration role: defines observable container/iterator behavior for basic blocks and instruction order caching, which many transforms and analyses rely on.
- Risks: splice tests are structural and assume ilist semantics closely; representation-level changes could invalidate exact expectations. `EXPENSIVE_CHECKS` death test is conditional.
- Study notes: removal/erase intentionally does not invalidate instruction-order caches, while insertion/splice does. The PHI tests also show `phis()` is a filtered range over the leading PHI prefix only.
