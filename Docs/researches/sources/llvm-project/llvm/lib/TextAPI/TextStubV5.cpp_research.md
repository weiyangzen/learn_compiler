# Research: sources/llvm-project/llvm/lib/TextAPI/TextStubV5.cpp

Source group: `group-006641-4eeb1a50cde8`
Grouped report: `Docs/researches/groups/group-006641-4eeb1a50cde8_research.md`

## `sources/llvm-project/llvm/lib/TextAPI/TextStubV5.cpp`
- Purpose: JSON parser/serializer for TextAPI TBD v5 documents.
- Important symbols: `JSONSymbol`, `InOrderAttrToTargets`, `TBDKey`/`Keys`, `JSONStubError`, helpers like `getRequiredValue`, `collectFromArray`, and the `StubParser` namespace; public entrypoints `MachO::getInterfaceFileFromJSON()` and `serializeInterfaceFileToJSON()`.
- Dependencies: `llvm::json`, TextAPI `InterfaceFile`, `Target`, `PackedVersion`, `SymbolFlags`, plus target formatting helpers such as `getTargetTripleName()` / `getOSAndEnvironmentName()`.
- Integration role: converts the richer v5 JSON schema into `InterfaceFile`, including multi-library `"libraries"` documents, segmented symbol sections (`text` vs `data`), per-target metadata, rpaths, and v5-only flags like simulator support.
- Risks: several sections intentionally “take first for now” (`install_names`, version arrays, swift ABI arrays), so multi-entry arrays are not fully modeled; `getTargets()`/other parsers silently fall back to enclosing target lists when a section target parse fails; `getUmbrellaSection()` stores `Targets` rather than `MappedTargets`, which looks like a likely target-association bug; undefined symbols are only serialized when the file is not two-level namespace.
- Study notes: read parse and serialize halves together. The code is schema-driven and mostly symmetric, but there are deliberate asymmetries around defaults, insertion order (`rpaths`), and fallback handling.
