# Research: sources/llvm-project/llvm/utils/TableGen/Basic/SDNodeProperties.cpp

Source group: `group-007274-58ff72d48b92`
Grouped report: `Docs/researches/groups/group-007274-58ff72d48b92_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Basic/SDNodeProperties.cpp`
- Purpose: converts `Properties` lists on SD pattern operator records into a packed bitmask.
- Important symbols: `parseSDPatternOperatorProperties`; uses `StringSwitch` over names like `SDNPCommutative`, `SDNPMayLoad`, `SDNPMemOperand`, `SDNPVariadic`.
- Dependencies/integration/risk/study notes: paired directly with `SDNodeProperties.h` enum values and reused by intrinsic parsing; failure mode is strict `PrintFatalError` on unknown property names, so enum/string drift would break code generation immediately.
