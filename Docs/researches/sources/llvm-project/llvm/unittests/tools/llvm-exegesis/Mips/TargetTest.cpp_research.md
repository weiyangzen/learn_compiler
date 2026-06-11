# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/Mips/TargetTest.cpp

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/Mips/TargetTest.cpp`
- Verifies exact instruction sequences emitted by Mips `setRegTo` for 16- and 32-bit values on GPR32/GPR64, plus default perf counters.
- Uses custom matchers (`IsImm`, `IsReg`, `OpcodeIs`, `IsLoadLow16BitImm`, `IsLoadHigh16BitImm`, `IsShift`) to pin backend codegen decisions.
- Risk: these tests are intentionally brittle to backend lowering changes; they are strong regression guards for constant-materialization policy.
