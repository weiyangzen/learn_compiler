# Research: sources/perfetto/ui/src/plugins/com.google.PerfettoMcp/tool_registry.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.google.PerfettoMcp/tool_registry.ts`
Purpose: in-process replacement for MCP server/client transport with schema validation and Gemini-schema export. Key symbols: `ToolRegistry.tool()`, `list()`, `call()`, `ToolResult`, and `zodToGeminiSchema()`. Dependencies/integration: used by the plugin to register trace/UI tools and by `GeminiChat` for tool declarations and dispatch. Risks/study notes: JSON-schema conversion depends on zod private `_def.typeName`; unsupported schema kinds degrade to `{type: 'string'}`; duplicate tool names silently overwrite map entries.
