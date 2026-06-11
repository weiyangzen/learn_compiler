# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/X86/SchedClassResolutionTest.cpp

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/X86/SchedClassResolutionTest.cpp`
- Tests idealized processor-resource pressure decomposition on X86 by mapping named ports (`HWPort0`, `HWPort1`, `HWPort5`, `HWPort6`, `HWPort05`, `HWPort0156`) from the Haswell-like schedule model.
- Important symbol is `computeIdealizedProcResPressure`, with expectations that composite resources split evenly across constituent ports.
- Risk: tightly coupled to schedule-model naming and structure; useful as a semantic guard on scheduling analysis, not just a unit test.
