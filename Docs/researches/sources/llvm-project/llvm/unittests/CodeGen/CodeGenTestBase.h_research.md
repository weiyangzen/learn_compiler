# Research: sources/llvm-project/llvm/unittests/CodeGen/CodeGenTestBase.h

Source group: `group-007232-0bcfedf41c11`
Grouped report: `Docs/researches/groups/group-007232-0bcfedf41c11_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/CodeGenTestBase.h`
- Purpose: shared `testing::Test` fixture for codegen unit tests that need a `TargetMachine`, analysis managers, `MachineModuleInfo`, MIR parsing, and a loaded `Module`.
- Key symbols: `setUpImpl()` creates the target from triple/CPU/features, registers `Loop/Function/CGSCC/Module/MachineFunction` analyses via `PassBuilder`, and wires `MachineModuleAnalysis`; `parseMIR()` builds a `MIRParser`, parses IR + machine functions, and applies the target datalayout; `getMF()` pulls `MachineFunctionAnalysis` out of `FAM`.
- Dependencies/integration/risks: depends on new-pass-manager analysis registration and MIR parser correctness, so tests using it are sensitive to missing target registration and invalid MIR; failures mostly become `GTEST_SKIP()` or `false`, which keeps fixtures simple but can hide why setup failed unless the caller adds diagnostics.
