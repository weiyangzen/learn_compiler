# Research: sources/llvm-project/llvm/tools/dsymutil/DwarfLinkerForBinary.cpp

Source group: `group-007196-360d3529e5fc`
Grouped report: `Docs/researches/groups/group-007196-360d3529e5fc_research.md`

## `sources/llvm-project/llvm/tools/dsymutil/DwarfLinkerForBinary.cpp`
- Purpose: main `dsymutil` link engine for one `DebugMap`; loads object DWARF, configures classic/parallel `DWARFLinker`, emits linked DWARF, remarks, relocation YAML, Swift artifacts, embedded resources, and Mach-O dSYM companion output.
- Important symbols: `DwarfLinkerForBinary::link/linkImpl`, `loadObject` overloads, `emitRelocations`, `emitRemarks`, `copySwiftInterfaces`, `copyEmbeddedResources`, `copySwiftReflectionMetadata`, `AddressManager`, `DwarfLinkerForBinaryRelocationMap`, `setAcceleratorTables`.
- Dependencies: `BinaryHolder` for cached object access; `DebugMap/DebugMapObject`; LLVM DWARF linker/streamer APIs; `remarks::RemarkLinker`; Mach-O helpers in `MachOUtils`; Swift module parser; filesystem APIs for bundle resources.
- Integration role: this is the bridge between parsed debug maps and emitted dSYM output. It also carries linker policy from `LinkOptions` into the lower-level DWARF linker and post-processes Mach-O-specific payloads.
- Risks: warning/error reporting uses `try_lock()` and silently drops diagnostics under contention; DWARF5 relocation persistence is still marked `FIXME`; remark parse errors are explicitly not fully surfaced; Swift reflection relocation code assumes paired relocations and section ordering/alignment conventions; several failure paths degrade to warnings and continue with partial output.
- Study notes: track the control flow in `linkImpl` in order: streamer setup -> linker config -> optional Swift reflection pre-copy -> CAS config collection -> per-object loading/addition -> target DWARF version/accel tables -> `link()` -> remarks/resources/final Mach-O companion generation. `AddressManager` is the key for translating debug-map symbol mappings into reloc adjustments consumed by the DWARF linker.
