# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyClassDefinitionDumper.h

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyClassDefinitionDumper.h`
- Declares the class-definition pretty-printer.
- Important members: `LinePrinter &Printer` and `DumpedAnything` state used to manage trailing formatting.
- Integration role: `PDBSymDumper` specialization for UDT-centric output.
- Study note: overload on `ClassLayout` lets callers bypass symbol-to-layout construction if they already have a computed layout.
