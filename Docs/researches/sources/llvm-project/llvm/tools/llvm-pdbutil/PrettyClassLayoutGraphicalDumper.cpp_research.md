# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyClassLayoutGraphicalDumper.cpp

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyClassLayoutGraphicalDumper.cpp`
- Renders graphical/structured class layout output, including padding regions, base classes, data members, nested UDT recursion, vtables, enums, typedefs, and member functions.
- Important symbols: constructor parameters `RecurseLevel`/`InitialOffset`; `start(const UDTLayoutBase&)`; `printPaddingRow`; `shouldRecurse`; `dump` overloads for base classes, data, vtables, enums, typedefs, functions.
- Dependencies: `UDTLayoutBase`/layout item hierarchy, other pretty dumpers (`VariableDumper`, `EnumDumper`, `TypedefDumper`, `FunctionDumper`), `BitVector` used-bytes map, and global pretty options.
- Integration role: engine behind class layout visualization, used by `PrettyClassDefinitionDumper`.
- Risks / study notes: padding detection relies on `usedBytes()` and current layout item offsets, so empty bases and zero-sized constructs need special handling. Function dumping is filtered by exclusion lists and compiler-generated flags.
