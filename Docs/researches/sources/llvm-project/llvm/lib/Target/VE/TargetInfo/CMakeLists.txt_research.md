# Research: sources/llvm-project/llvm/lib/Target/VE/TargetInfo/CMakeLists.txt

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/TargetInfo/CMakeLists.txt`
- Purpose: builds the `LLVMVEInfo` target-info component.
- Important symbols/config: single source `VETargetInfo.cpp`; links `MC` and `Support`; added to component `VE`.
- Dependencies/integration: lowest VE registration layer.
- Risks: minimal build-only file.
- Study notes: mirrors the SystemZ target-info layout.
