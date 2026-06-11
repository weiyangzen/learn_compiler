# Research: sources/llvm-project/llvm/unittests/CodeGen/SelectionDAGTestBase.h

Source group: `group-007235-8d000ba7e683`
Grouped report: `Docs/researches/groups/group-007235-8d000ba7e683_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/SelectionDAGTestBase.h`
- Purpose: shared fixture for SelectionDAG unit tests.
- Important symbols/config: `SetUpTestCase()` initializes targets/MCs; `SetUp()` creates a tiny AArch64 module with global `@g` and alias `@g_alias`, builds an AArch64 `TargetMachine` with `+sve`, parses IR, creates `MachineFunction`, then initializes a `SelectionDAG` with `OptimizationRemarkEmitter`.
- Dependencies: LLVM parser, `MachineModuleInfo`, `TargetLowering`, target registry, and gtest `Test`.
- Integration role: centralizes reproducible DAG-test setup, especially access to a valid `TargetMachine`, data layout, global/alias symbols, and helper accessors for legalization actions.
- Risks: fixture is target-dependent despite not testing AArch64 specifically; missing AArch64 support causes graceful skips. `MachineModuleInfo` is stack-local during setup but only used to initialize owned objects.
- Study notes: this header explains why many DAG tests can rely on scalable vector support and alias/global fixtures without repeating boilerplate.
