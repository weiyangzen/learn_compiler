# Research: sources/llvm-project/llvm/unittests/Support/DynamicLibrary/PipSqueak.cpp

Source group: `group-007257-9f79d890e3c4`
Grouped report: `Docs/researches/groups/group-007257-9f79d890e3c4_research.md`

## `sources/llvm-project/llvm/unittests/Support/DynamicLibrary/PipSqueak.cpp`
- Purpose: implements plugin-side exported behaviors used to test constructor/destructor order and symbol override semantics.
- Important symbols: `Global` and `Local` static objects mutate external `std::string`/`std::vector<std::string>` state through `SetStrings` and `TestOrder`; `PIPSQUEAK_TESTA_RETURN` is set to `"LibCall"` before reusing `ExportedFuncs.cpp`.
- Dependencies/integration: relies on `PipSqueak.h` and module loading from `DynamicLibraryTest.cpp`; static object lifetime is central to unload/shutdown behavior.
- Risks/study notes: the file intentionally uses global/static lifetime side effects, so it is sensitive to platform loader unload rules and to the Linux `nodelete` linker flag disabled in CMake.
