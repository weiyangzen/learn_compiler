# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/DumpOutputStyle.h

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/DumpOutputStyle.h`
- Declares the structured dump output style and its internal stats helper.
- Important symbols: `StatCollection` accumulates count/size by kind; `DumpOutputStyle` exposes many targeted dump routines and owns `InputFile`, optional `TypeReferenceTracker`, `LinePrinter`, and `StreamPurposes`.
- Integration role: concrete `OutputStyle` for the primary `dump` subcommand behavior of `llvm-pdbutil`.
- Study note: the interface explicitly separates PDB-only and object-file-only paths (`dumpTypesFromObjectFile`, `dumpModuleSymsForObj`, `dumpModuleSymsForPdb`), mirroring split backends in the implementation.
