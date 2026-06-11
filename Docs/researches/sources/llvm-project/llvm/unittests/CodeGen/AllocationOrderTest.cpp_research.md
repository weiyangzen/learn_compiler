# Research: sources/llvm-project/llvm/unittests/CodeGen/AllocationOrderTest.cpp

Source group: `group-007231-bfd69e079a43`
Grouped report: `Docs/researches/groups/group-007231-bfd69e079a43_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/AllocationOrderTest.cpp`
- Purpose: tests register allocation ordering logic from the internal `AllocationOrder` utility.
- Important symbols: helper `loadOrder`, constructor inputs `Hints`, `Order`, and `HardHints`, plus iterator method `isHint()` and `getOrderLimitEnd`.
- Dependencies: private header `../lib/CodeGen/AllocationOrder.h`.
- Integration role: protects allocator heuristics around hint precedence, duplicate suppression, and limit-based truncation.
- Risks: because it includes a private library header, structural refactors in `lib/CodeGen` directly affect this test.
- Study notes: “hard hints” mean the iteration domain collapses to hints only; ordinary hints are prefixed but still fall through to the full order.
