# Research: sources/llvm-project/llvm/lib/Target/SystemZ/TargetInfo/CMakeLists.txt

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/TargetInfo/CMakeLists.txt`
- Purpose: builds the lightweight `LLVMSystemZInfo` component containing target registration info.
- Important symbols/config: single source `SystemZTargetInfo.cpp`; links `MC` and `Support`; added to component `SystemZ`.
- Dependencies/integration: this is the bottom layer used before full MC/codegen registration.
- Risks: minimal; build graph issues here would prevent target discovery.
- Study notes: useful to distinguish “target info” from full backend codegen libraries.
