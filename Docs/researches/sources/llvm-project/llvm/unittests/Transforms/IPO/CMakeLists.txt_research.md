# Research: sources/llvm-project/llvm/unittests/Transforms/IPO/CMakeLists.txt

Source group: `group-007268-f58f5881dc01`
Grouped report: `Docs/researches/groups/group-007268-f58f5881dc01_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/IPO/CMakeLists.txt`
Purpose: defines the IPO unit test binary and its source list.

Important configuration: links `Analysis`, `AsmParser`, `Core`, `IPO`, `Support`, `TargetParser`, and `TransformUtils`; builds `IPOTests` from `LowerTypeTests.cpp`, `WholeProgramDevirt.cpp`, `AttributorTest.cpp`, `FunctionSpecializationTest.cpp`, `ImportIDTableTests.cpp`, and `MergeFunctionsTest.cpp`.

Dependencies/integration: collects multiple IPO-focused test files into one unittest target. The link component list reflects the passes and utilities referenced by those tests.

Risks/study notes: new IPO tests need both source-list inclusion and sufficient link components. This file is the build-level inventory of IPO coverage in this subset.
