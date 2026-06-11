# Research: sources/llvm-project/llvm/tools/llvm-ar/CMakeLists.txt

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-ar/CMakeLists.txt`
Purpose: build recipe for the `llvm-ar` multi-call binary. Important configuration: links archive/object/driver components, enables `GENERATE_DRIVER`, and declares symlinked entrypoints `llvm-ranlib`, `llvm-lib`, `llvm-dlltool`, plus optional binutils-style symlinks when `LLVM_INSTALL_BINUTILS_SYMLINKS` is on. Dependencies: `intrinsics_gen` and broad LLVM archive/object/target parser support. Integration role: turns one executable into several tool personalities selected by invocation name. Risk/study note: behavior depends on install-time symlink layout, which is central to the dispatch logic in `llvm-ar.cpp`.
