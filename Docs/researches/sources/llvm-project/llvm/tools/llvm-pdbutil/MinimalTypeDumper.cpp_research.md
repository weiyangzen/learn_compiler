# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/MinimalTypeDumper.cpp

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/MinimalTypeDumper.cpp`
- Implements compact dumping for CodeView type streams and field/member records.
- Important symbols: formatting helpers for class/pointer/modifier/calling-convention/member attributes; `MinimalTypeDumpVisitor::visitTypeBegin/End`; `visitKnownRecord` overloads for `ClassRecord`, `UnionRecord`, `EnumRecord`, `ProcedureRecord`, `PointerRecord`, `FieldListRecord`, etc.; member-record handlers for bases, methods, fields, and enumerators.
- Dependencies: CodeView type visitation, `LazyRandomTypeCollection`, optional `TypeReferenceTracker`, optional `TpiStream` for forward-ref resolution and hash display, and `LinePrinter`.
- Integration role: backend for `DumpOutputStyle` type/ID printing, including object-file CodeView sections and PDB TPI/IPI streams.
- Risks / study notes: forward-reference labeling changes if `Stream->supportsTypeLookup()` and `DontResolveForwardRefs` allow lookup. Hash comparison in `visitTypeBegin` exposes mismatches between stored and recomputed hashes, which is valuable for corruption/debugging.
