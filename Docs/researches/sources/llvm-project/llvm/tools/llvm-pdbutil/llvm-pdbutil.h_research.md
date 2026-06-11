# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/llvm-pdbutil.h

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/llvm-pdbutil.h`
Shared declarations for command-line option namespaces and a few cross-file helpers. It defines enums such as `ModuleSubsection`, `pretty::ClassDefinitionFormat`, `ClassSortMode`, `SymbolSortMode`, `SymLevel`, `bytes::NumberRange`, and `explain::InputFileType`, plus extern declarations for all cross-TU `cl::opt`/`cl::list` variables and helper prototypes like `getTypeLength()`. Integration role is purely structural: this header is the common contract between the monolithic driver and supporting output/dumper implementations.
