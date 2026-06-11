# Research: sources/llvm-project/llvm/tools/dsymutil/MachOUtils.cpp

Source group: `group-007196-360d3529e5fc`
Grouped report: `Docs/researches/groups/group-007196-360d3529e5fc_research.md`

## `sources/llvm-project/llvm/tools/dsymutil/MachOUtils.cpp`
- Purpose: Mach-O-specific emission helpers for dsymutil, including universal binary assembly via `lipo` and construction of the Mach-O dSYM companion file.
- Important symbols: `ArchAndFile`, `generateUniversalBinary`, `generateDsymCompanion`, `getArchName`, internal helpers `transferSymbols`, `transferSegmentAndSections`, `createDwarfSegment`, `iterateOnSegments`.
- Dependencies: Mach-O object/MC writer APIs, `BinaryHolder`, `DebugMap`, `LinkOptions`, `NonRelocatableStringpool`, filesystem/process helpers.
- Integration role: final serialization layer for Mach-O dSYM outputs after DWARF linking has produced MC sections.
- Risks: optional `--allow-section-header-offset-overflow` deliberately emits non-standard Mach-O; relocation patching at the end requires a seekable output stream; segment/address placement logic depends on existing segment layout and may only warn if VM space is exhausted.
- Study notes: `generateDsymCompanion` reuses selected metadata from the input binary (`UUID`, `LC_BUILD_VERSION`, symbol table, `eh_frame`, pseudo-probe sections), then appends a fresh `__DWARF` segment and applies deferred Swift-reflection relocations once the final DWARF VM address is known.
