# Research: sources/llvm-project/llvm/unittests/CGData/StableFunctionMapRecordTest.cpp

Source group: `group-007231-bfd69e079a43`
Grouped report: `Docs/researches/groups/group-007231-bfd69e079a43_research.md`

## `sources/llvm-project/llvm/unittests/CGData/StableFunctionMapRecordTest.cpp`
- Purpose: tests record-level printing and round-tripping for `StableFunctionMap`.
- Important symbols: `StableFunctionMapRecord`, `StableFunction`, `CGDataPatchItem`, `CGDataOStream::patch`, YAML serialization helpers.
- Dependencies: codegen data writer, YAML, gmock/gtest.
- Integration role: preserves stable persisted form for mergeability metadata about functions.
- Risks: binary serialization requires a patch phase after initial write; forgetting that in real code would break offsets, and this test specifically models the intended usage.
- Study notes: ordering is defined by hash, then module name, then function name.
