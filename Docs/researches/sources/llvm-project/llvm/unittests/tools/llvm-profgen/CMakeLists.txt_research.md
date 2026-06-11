# Research: sources/llvm-project/llvm/unittests/tools/llvm-profgen/CMakeLists.txt

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-profgen/CMakeLists.txt`
- Builds `LLVMProfgenTests` from `ContextCompressionTest.cpp`, links `Support` and `LLVMTestingSupport`, and depends on `intrinsics_gen`.
- Very small target focused on profile-generation helper logic.
- Integration role: dedicated unit-test hook for `llvm-profgen`.
