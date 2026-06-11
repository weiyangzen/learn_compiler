# Research: sources/llvm-project/llvm/unittests/Support/DynamicLibrary/DynamicLibraryTest.cpp

Source group: `group-007257-9f79d890e3c4`
Grouped report: `Docs/researches/groups/group-007257-9f79d890e3c4_research.md`

## `sources/llvm-project/llvm/unittests/Support/DynamicLibrary/DynamicLibraryTest.cpp`
- Purpose: tests dynamic loading, symbol lookup ordering, process-vs-library symbol resolution, and explicit `AddSymbol` overrides.
- Important symbols: `DynamicLibrary::getPermanentLibrary`, `getAddressOfSymbol`, `SearchForAddressOfSymbol`, `DynamicLibrary::SearchOrder`, `DynamicLibrary::AddSymbol`; helpers `LibPath`, `FuncPtr`, and `PtrFunc` bridge plugin paths and `void*` symbol addresses.
- Dependencies/integration: depends on generated plugins from sibling CMake, `PipSqueak.h`, filesystem/path helpers, and gtest; skipped for HWASan builds and limited to platforms with `_WIN32` or `dlopen`.
- Risks/study notes: behavior depends on loader semantics and symbol interposition rules; tests intentionally distinguish process symbol `TestA` from plugin `TestA`, so changes to export visibility or search defaults will surface here.
