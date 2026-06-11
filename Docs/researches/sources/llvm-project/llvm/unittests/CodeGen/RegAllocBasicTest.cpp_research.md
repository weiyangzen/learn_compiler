# Research: sources/llvm-project/llvm/unittests/CodeGen/RegAllocBasicTest.cpp

Source group: `group-007235-8d000ba7e683`
Grouped report: `Docs/researches/groups/group-007235-8d000ba7e683_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/RegAllocBasicTest.cpp`
- Purpose: regression test for deterministic `CompSpillWeight` ordering in the basic register allocator.
- Important symbols/config: constructs three `LiveInterval`s with controlled weights/register numbers and checks both pairwise comparator outcomes and `std::priority_queue` ordering.
- Dependencies: private allocator header `../../lib/CodeGen/RegAllocBasic.h`, `LiveInterval`, and standard `priority_queue`.
- Integration role: protects allocator determinism when spill weights tie, preventing heap-layout-dependent behavior across ASAN or unrelated memory perturbations.
- Risks: this targets comparator semantics only; it does not validate broader allocator behavior or tie-break policy desirability.
- Study notes: the intended priority rule is “higher spill weight first, then higher virtual register number for equal weights.”
