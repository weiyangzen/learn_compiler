# Research: sources/llvm-project/llvm/tools/llvm-rc/ResourceFileWriter.h

Source group: `group-007212-cf57f82c7b23`
Grouped report: `Docs/researches/groups/group-007212-cf57f82c7b23_research.md`

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceFileWriter.h`
- Purpose: declares the visitor-based `.res` serializer and its persistent writer state.
- Important symbols: `WriterParams` carries include paths, INCLUDE suppression, input-file path, and codepage; `ResourceFileWriter` exposes visitor overrides plus `dumpAllStringTables`.
- State model: `ObjectData` stores resource-local/default attributes such as language, version, styles, caption, font, class, and menu; `StringTableInfo` groups strings into 16-entry bundles keyed by `(bundle id, language)`.
- Important helpers declared: `writeResource`, resource-specific `write*Body` methods, `writeCString`, `writeIntOrString`, `writeRCInt`, `appendFile`, `padStream`, and `loadFile`.
- Dependencies: tied to `ResourceScriptStmt.h` and `ResourceVisitor.h`, so it sits directly on top of the RC AST/visitor design.
- Integration role: defines the main serialization interface used by the rest of `llvm-rc`.
- Risks: writer behavior depends on mutable `ObjectData` and `AppendNull`; callers must use visits in the correct order and flush string tables separately via `dumpAllStringTables()`.
- Study notes: the separation between immediate resource emission and deferred STRINGTABLE bundle emission is the main lifecycle detail in this header.
