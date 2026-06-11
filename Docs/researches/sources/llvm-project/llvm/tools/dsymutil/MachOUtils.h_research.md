# Research: sources/llvm-project/llvm/tools/dsymutil/MachOUtils.h

Source group: `group-007196-360d3529e5fc`
Grouped report: `Docs/researches/groups/group-007196-360d3529e5fc_research.md`

## `sources/llvm-project/llvm/tools/dsymutil/MachOUtils.h`
- Purpose: declarations for Mach-O helper types and entry points used by dsymutil.
- Important symbols: `ArchAndFile`, `DwarfRelocationApplicationInfo`, `generateUniversalBinary`, `generateDsymCompanion`, `getArchName`.
- Dependencies: VFS, filesystem types, forward declarations for `MCStreamer`, `raw_fd_ostream`, `DebugMap`, `LinkOptions`.
- Integration role: shared interface between `dsymutil.cpp`, `DwarfLinkerForBinary.cpp`, and Mach-O emission code.
- Risks: `DwarfRelocationApplicationInfo` stores a signed 32-bit patch value but addresses/offsets are 64-bit, so callers must precompute values safely.
- Study notes: `ArchAndFile` owns temp output lifecycle; destructor cleanup is automatic unless the file gets renamed/copied away.
