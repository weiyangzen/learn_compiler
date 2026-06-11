# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/CMakeLists.txt

Source group: `group-007242-bfb735f98d17`
Grouped report: `Docs/researches/groups/group-007242-bfb735f98d17_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/CMakeLists.txt`
- Purpose: declares the `OrcJITTests` unit-test target and its LLVM component/library dependencies.
- Important configuration: `LLVM_LINK_COMPONENTS` pulls in core ORC/JIT infrastructure (`ExecutionEngine`, `OrcJIT`, `OrcShared`, `OrcTargetProcess`, `JITLink`, `RuntimeDyld`, `native`, etc.). `add_llvm_unittest` enumerates all test translation units and enables `EXPORT_SYMBOLS`.
- Dependencies: target links privately against `LLVMTestingSupport` and `${ORC_JIT_TEST_LIBS}` in addition to the LLVM link components.
- Integration role: this is the build manifest tying together API tests, object-format tests, memory-manager tests, and helper sources under one gtest binary.
- Risks / study notes: test coverage availability depends on this list staying aligned with added/removed source files and with required LLVM components; `EXPORT_SYMBOLS` implies some tests depend on runtime-visible symbols.
