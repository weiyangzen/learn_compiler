# Research: sources/llvm-project/llvm/unittests/Linker/LinkModulesTest.cpp

Source group: `group-007251-75935e83d3c2`
Grouped report: `Docs/researches/groups/group-007251-75935e83d3c2_research.md`

## `sources/llvm-project/llvm/unittests/Linker/LinkModulesTest.cpp`
- Purpose: exercises module linking behavior around block addresses, type merging, empty modules, C API linking, metadata movement, and intrinsic remangling.
- Important symbols/configuration: `LinkModuleTest` builds a module containing `BlockAddress` constants in a global initializer; helpers `getExternal`/`getInternal` synthesize simple modules. Notable tests: `MoveDistinctMDs` checks metadata node identity preservation, `RemangleIntrinsics` checks struct-name-based intrinsic name changes across same-context parsed modules.
- Dependencies/integration/risk/study notes: integrates `Linker::linkModules`, `LLVMLinkModules2`, IR parsing, metadata uniquing, and diagnostic handlers. Risks are in context-sensitive type renaming and metadata ownership transfer; these are exactly the sorts of linker bugs that do not show up in simple symbol-only tests.
