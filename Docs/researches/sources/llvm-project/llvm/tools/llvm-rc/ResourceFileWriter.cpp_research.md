# Research: sources/llvm-project/llvm/tools/llvm-rc/ResourceFileWriter.cpp

Source group: `group-007212-cf57f82c7b23`
Grouped report: `Docs/researches/groups/group-007212-cf57f82c7b23_research.md`

## `sources/llvm-project/llvm/tools/llvm-rc/ResourceFileWriter.cpp`
- Purpose: serializes parsed RC resources into Windows `.res` binary format using a visitor over resource AST nodes.
- Important symbols: `ContextKeeper` saves/restores resource-local state; string/number validation helpers (`checkNumberFits`, `checkSignedNumberFits`, `processString`); `ResourceFileWriter::writeResource` emits common resource headers and body; many `visit*` / `write*Body` methods implement per-resource encodings.
- String handling: `processString` strips quotes, applies codepage conversion (`CpUtf8`, `CpWin1252`, ASCII-only fallback), handles RC-specific escapes, and supports three null-handling modes. This is central to correctness across menus, string tables, and user-defined resources.
- Resource coverage visible here: null resources, accelerators, bitmaps, icons/cursors and their group resources, dialogs and controls, HTML, menus/MENUEX, string tables, user-defined resources, and VERSIONINFO blocks/values.
- Dependencies: uses `llvm/Object/WindowsResource.h`, endian helpers, `MemoryBuffer`, filesystem/path/process utilities, and RC AST types such as `RCResource`, `Control`, `MenuDefinition`, `VersionInfoBlock`, `StringTableResource`.
- Integration role: this is the binary backend of `llvm-rc`; parser-produced AST and statement objects are lowered here into exact `.res` layout.
- Risks: many format rules are encoded manually, including alignment, mixed 16/32-bit fields, signed-vs-unsigned checks, icon/cursor special cases, and RC-compatible string escape quirks. Small mistakes here become binary-format incompatibilities rather than obvious compile errors.
- Study notes: `writeResource` is the common framing routine worth understanding first; after that, study `processString`, dialog/control emission, string-table bundling, and VERSIONINFO emission, since they embed the most policy.
