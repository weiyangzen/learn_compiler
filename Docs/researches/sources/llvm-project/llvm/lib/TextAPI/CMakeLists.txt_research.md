# Research: sources/llvm-project/llvm/lib/TextAPI/CMakeLists.txt

Source group: `group-006640-07b766383460`
Grouped report: `Docs/researches/groups/group-006640-07b766383460_research.md`

## `sources/llvm-project/llvm/lib/TextAPI/CMakeLists.txt`
- Purpose: declares the main `LLVMTextAPI` component and its binary-reader subdirectory.
- Important symbols/config: builds core TextAPI sources such as `InterfaceFile.cpp`, `Platform.cpp`, `RecordsSlice.cpp`, `Symbol.cpp`, `Target.cpp`; links `Support`, `BinaryFormat`, `TargetParser`.
- Dependencies/integration/risks/study notes: central packaging layer for Mach-O TextAPI support. Any omitted source here disappears from the component even if headers exist.
