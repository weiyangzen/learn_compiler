# Research: sources/perfetto/ui/src/base/string_utils.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/string_utils.ts`
Purpose: binary/text encoding helpers plus a few SQL/UI string utilities. Important symbols: base64 wrappers over `@protobufjs/base64`, `utf8Encode/Decode`, reversible `binaryEncode/Decode`, `sqliteString`, `sqlNameSafe`, `undoCommonChatAppReplacements`, `cropText`, and `splitLinesNonEmpty`. Dependencies/integration: used by WASM/proto tooling, SQL name generation, and UI text rendering. Risks/study notes: `cropText()` manually avoids splitting surrogate pairs; `binaryEncode/Decode` are for JSON-safe byte transport, not general text.
