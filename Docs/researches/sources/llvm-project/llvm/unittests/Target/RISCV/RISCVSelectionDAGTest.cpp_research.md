# Research: sources/llvm-project/llvm/unittests/Target/RISCV/RISCVSelectionDAGTest.cpp

Source group: `group-007265-df819e1f8606`
Grouped report: `Docs/researches/groups/group-007265-df819e1f8606_research.md`

## `sources/llvm-project/llvm/unittests/Target/RISCV/RISCVSelectionDAGTest.cpp`
Purpose: checks `SelectionDAG::computeKnownBits` for RISCV-specific `RISCVISD::SRLW` reasoning. Important symbols are the `RISCVSelectionDAGTest` fixture, hand-built DAG nodes for masked input, `SRLW`, and final `AND`, plus the expected `KnownBits.Zero`/`One` values. Dependencies include asm parsing to create a minimal module, `TargetMachine`, `SelectionDAG`, `OptimizationRemarkEmitter`, and `KnownBits`. Integration role: locks target-specific bit-propagation logic that optimizations rely on before instruction selection. Study note: the test is intentionally derived from a documented optimized DAG pattern, making it a good map from IR semantics to DAG-known-bits behavior.
