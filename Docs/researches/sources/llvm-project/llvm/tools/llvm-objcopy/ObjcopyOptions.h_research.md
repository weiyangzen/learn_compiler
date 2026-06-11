# Research: sources/llvm-project/llvm/tools/llvm-objcopy/ObjcopyOptions.h

Source group: `group-007207-2a34be6bab96`
Grouped report: `Docs/researches/groups/group-007207-2a34be6bab96_research.md`

## `sources/llvm-project/llvm/tools/llvm-objcopy/ObjcopyOptions.h`
Declares the parser API and the top-level `DriverConfig` container. `DriverConfig` holds one or more `ConfigManager` instances plus a `BumpPtrAllocator` that backs matcher/string lifetimes, which matters because strip can fan out one invocation into multiple per-file configs. Integration role is straightforward: `llvm-objcopy.cpp` calls these functions to obtain executable plans, and other files rely on the shared config model defined in `llvm/ObjCopy/ConfigManager.h`. Study note: the comments document an important invariant: objcopy/install-name-tool/bitcode-strip expect one config, strip may produce many.
