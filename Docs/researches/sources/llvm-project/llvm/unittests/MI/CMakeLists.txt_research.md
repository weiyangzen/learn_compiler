# Research: sources/llvm-project/llvm/unittests/MI/CMakeLists.txt

Source group: `group-007251-75935e83d3c2`
Grouped report: `Docs/researches/groups/group-007251-75935e83d3c2_research.md`

## `sources/llvm-project/llvm/unittests/MI/CMakeLists.txt`
- Purpose: defines the `MITests` target for machine-instruction layer tests.
- Important symbols/configuration: links all built targets plus `CodeGen`, `CodeGenTypes`, `Core`, `MC`, `MIRParser`, `Support`, `Target`, and `TargetParser`; currently only `LiveIntervalTest.cpp` is listed.
- Dependencies/integration/risk/study notes: build glue only, but it shows MI tests depend on a much heavier backend/codegen stack than most IR or MC unit targets.
