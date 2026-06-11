# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsModuleISelDAGToDAG.cpp

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsModuleISelDAGToDAG.cpp`
Provides a tiny `MachineFunctionPass` that resets the active `MipsTargetMachine` subtarget per function before DAG instruction selection. Its only real dependency is `TargetPassConfig` plus preservation of `StackProtector`; integration-wise it exists to keep per-function subtarget selection coherent, and the main study note is that `runOnMachineFunction` always returns `false`, so it is intentionally a state-refresh pass rather than a mutating transform.
