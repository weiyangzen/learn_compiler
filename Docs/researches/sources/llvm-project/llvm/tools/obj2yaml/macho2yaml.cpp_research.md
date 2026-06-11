# Research: sources/llvm-project/llvm/tools/obj2yaml/macho2yaml.cpp

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/obj2yaml/macho2yaml.cpp`
Purpose: Mach-O backend that serializes both thin and universal binaries into `MachOYAML` objects, including load commands, sections, relocations, DWARF, and `__LINKEDIT` metadata.  
Important symbols/deps: `MachODumper`, `dumpLoadCommands`, `extractSections`, `processLoadCommandData<>`, `dumpLinkEdit`, `dumpRebaseOpcodes`, `dumpBindOpcodes`, `dumpExportTrie`; depends on `MachOObjectFile`, `MachOUniversalBinary`, `DWARFContext`, `ObjectYAML`, LEB128 helpers, and Mach-O struct swap helpers.  
Integration/risk/study notes: integration hinges on decoding raw load-command payloads into strongly typed YAML plus preserving unknown tail bytes in `PayloadBytes`/`ZeroPadBytes`; the export-trie walker and opcode decoders are the most format-sensitive code paths, while malformed/debug sections fall back to raw bytes instead of structured YAML.
