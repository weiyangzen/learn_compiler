# Research: sources/llvm-project/llvm/lib/Testing/Support/SupportHelpers.cpp

Source group: `group-006640-07b766383460`
Grouped report: `Docs/researches/groups/group-006640-07b766383460_research.md`

## `sources/llvm-project/llvm/lib/Testing/Support/SupportHelpers.cpp`
- Purpose: test helper for locating unit test input directories relative to the running test binary.
- Important symbols/config: `findSrcDirMap` searches for `llvm.srcdir.txt` in the executable directory or parent; `getInputFileDirectory` asserts existence/openability with `EXPECT_TRUE`, reads the source root, then appends `Inputs`.
- Dependencies/integration/risks/study notes: depends on LLVM filesystem/path APIs, `MemoryBuffer`, and GTest macros. It is test-environment-sensitive: failures become test assertions, not recoverable errors.
