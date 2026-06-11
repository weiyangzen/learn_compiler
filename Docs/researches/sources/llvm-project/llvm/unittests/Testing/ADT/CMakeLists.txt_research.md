# Research: sources/llvm-project/llvm/unittests/Testing/ADT/CMakeLists.txt

Source group: `group-007267-bb1a16ecba2d`
Grouped report: `Docs/researches/groups/group-007267-bb1a16ecba2d_research.md`

## `sources/llvm-project/llvm/unittests/Testing/ADT/CMakeLists.txt`
- Purpose: defines the `TestingADTTests` unit test target for LLVM testing helpers around ADT containers.
- Important configuration: links only `Support`; compiles `StringMapEntryTest.cpp` and `StringMapTest.cpp`.
- Integration role: packages matcher/streaming helper tests separately from core ADT tests.
- Study note: the lack of extra link libraries suggests these helpers are header/light-library utilities layered on top of `llvm::StringMap`.
