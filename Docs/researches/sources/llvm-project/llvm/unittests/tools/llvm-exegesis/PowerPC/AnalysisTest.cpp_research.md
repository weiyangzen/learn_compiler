# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/PowerPC/AnalysisTest.cpp

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/PowerPC/AnalysisTest.cpp`
- Tests `computeIdealizedProcResPressure` on PowerPC scheduling resources by resolving named processor resources (`ALU`, `ALUE`, `ALUO`, `IP_AGEN`) from the subtarget model.
- Fixture dynamically maps resource names to indices, then asserts resulting normalized pressure maps.
- Risk/study note: resource-name lookup ties the test to a specific PPC scheduling model (`pwr9`); renaming resources or changing model composition will break it.
