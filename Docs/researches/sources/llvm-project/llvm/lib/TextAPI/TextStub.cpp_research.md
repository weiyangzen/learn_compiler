# Research: sources/llvm-project/llvm/lib/TextAPI/TextStub.cpp

Source group: `group-006641-4eeb1a50cde8`
Grouped report: `Docs/researches/groups/group-006641-4eeb1a50cde8_research.md`

## `sources/llvm-project/llvm/lib/TextAPI/TextStub.cpp`
- Purpose: core YAML reader/writer for Mach-O TextAPI `.tbd` formats v1-v4, plus dispatch to JSON v5 helpers. It normalizes between on-disk schemas and `InterfaceFile`.
- Important symbols: `ExportSection`, `UndefinedSection`, `SymbolSection`, `MetadataSection`, `UmbrellaSection`, `UUIDv4`; `MappingTraits<>` specializations; `NormalizedTBD` for v1-v3 and `NormalizedTBD_V4` for v4; `TextAPIReader::canRead/get`; `TextAPIWriter::writeToStream`.
- Dependencies: `TextAPIContext` carries parse mode, path, and `SkipUnknownTriples`; YAML traits from `llvm/Support/YAMLTraits.h`; Mach-O/TextAPI model types such as `InterfaceFile`, `Target`, `ArchitectureSet`, `PackedVersion`, `SymbolFlags`.
- Integration role: this is the format boundary for TextAPI. It groups symbols by arch/target, converts old Objective-C encodings for v1-v2 into v3/v4 model forms, preserves multi-document files, and routes v5 JSON to `getInterfaceFileFromJSON` / `serializeInterfaceFileToJSON`.
- Risks: `canRead()` uses simple prefix/suffix heuristics; `TextAPIReader::get()` assumes `Files.front()` exists after YAML parse; v4 parsing deliberately drops invalid targets when `SkipUnknownTriples` is enabled, which can silently shrink metadata/symbol coverage; older TBD formats default all symbols to `SymbolFlags::Data` because segment provenance is unavailable.
- Study notes: follow `MappingTraits<const InterfaceFile *>` first, then `NormalizedTBD{,_V4}::denormalize()`, then the reader/writer entrypoints. The biggest design theme is version-specific schema adaptation without changing the in-memory `InterfaceFile` model.
