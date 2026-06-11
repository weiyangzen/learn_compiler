# Research: sources/llvm-project/llvm/unittests/Analysis/SparsePropagation.cpp

Source group: `group-007229-10582b58f39a`
Grouped report: `Docs/researches/groups/group-007229-10582b58f39a_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/SparsePropagation.cpp`
- Purpose: unit tests for the generic `SparseSolver` framework via a deliberately small interprocedural constant-propagation-style lattice.
- Important symbols:
  - `IPOGrouping` splits one `Value*` into register/return/memory namespaces so interprocedural state can distinguish SSA values, function returns, and stored globals.
  - `TestLatticeKey = PointerIntPair<Value *, 2, IPOGrouping>` plus `LatticeKeyInfo<TestLatticeKey>` provide the solver’s key/value bridge.
  - `TestLatticeVal` models four states: `UndefinedVal`, `ConstantVal`, `OverdefinedVal`, `UntrackedVal`.
  - `TestLatticeFunc : AbstractLatticeFunction<...>` defines solver semantics: `ComputeLatticeVal`, `MergeValues`, and instruction transfer handlers (`visitCallBase`, `visitReturn`, `visitStore`, fallback `visitInst`).
  - `SparsePropagationTest` fixture embeds `Module`, `IRBuilder`, lattice, and solver.
- Dependencies/configuration: depends on `llvm/Analysis/SparsePropagation.h`, `IRBuilder`, `Module`, and gtest; no parser use, all IR is programmatically built.
- Integration role: demonstrates how downstream analyses are expected to specialize the generic sparse propagation engine, including custom lattice-key namespaces and multi-value updates from one instruction.
- Risks:
  - The toy lattice tracks only direct global-variable stores and direct calls; indirect calls and non-global memory immediately collapse to overdefined or ignored states.
  - `UntrackedVal` has solver-specific semantics where users are not notified; misuse in a real lattice can silently suppress propagation.
  - `visitInst` overdefines everything else, so the tests validate framework mechanics more than realistic propagation precision.
- Study notes: `ComputeInstructionState` and `visitCallBase` are the most useful examples for understanding solver extensibility, especially interprocedural merging and marking newly discovered blocks executable.
