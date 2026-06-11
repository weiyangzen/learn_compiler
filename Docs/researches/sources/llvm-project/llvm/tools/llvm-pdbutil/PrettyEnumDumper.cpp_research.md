# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyEnumDumper.cpp

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyEnumDumper.cpp`
Implements pretty printing for `PDBSymbolTypeEnum`. It distinguishes modified aliases (`getUnmodifiedTypeId()!=0`) from full definitions, emits qualifiers (`const`/`volatile`/`unaligned`), suppresses full bodies under `opts::pretty::NoEnumDefs`, and prints non-default underlying types via `BuiltinDumper`. Dependencies are `LinePrinter`, `PDBSymbolData` child enumeration, and global pretty options from `llvm-pdbutil.h`; risk points are the hard-coded “default enum base is 4-byte `int`” assumption and silent omission when `getUnderlyingType()` fails.
