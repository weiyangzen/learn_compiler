# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyTypeDumper.cpp

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyTypeDumper.cpp`
Top-level pretty type traversal for `PDBSymbolExe`. It groups output by type category under option gates (`Enums`, `Funcsigs`, `Typedefs`, `Arrays`, `Pointers`, `VTShapes`, `Classes`), filters exclusions via `LinePrinter`, and handles class-layout sorting/filtering with `ClassLayout`, padding thresholds, and `opts::pretty::ClassOrder`. Important helpers are `filterAndSortClassDefs`, `dumpSymbolCategory`, and `printClassDecl`; risks include potentially expensive full precomputation for large type sets, duplicate filtering logic split between generic and class-specific paths, and division by `getSize()` in padding-percentage comparators without visible zero-size guarding.
