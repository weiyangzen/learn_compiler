# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyClassLayoutGraphicalDumper.h

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PrettyClassLayoutGraphicalDumper.h`
- Declares the graphical class-layout dumper.
- Important state: current layout item, recursion level, base offset, current absolute offset, and `DumpedAnything`.
- Integration role: reusable `PDBSymDumper` specialized for traversing `UDTLayoutBase` structures rather than arbitrary symbol trees.
- Study note: split dump overloads distinguish layout-backed symbol kinds from non-layout items that can still appear in class output.
