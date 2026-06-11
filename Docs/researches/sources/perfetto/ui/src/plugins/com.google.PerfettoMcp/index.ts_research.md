# Research: sources/perfetto/ui/src/plugins/com.google.PerfettoMcp/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.google.PerfettoMcp/index.ts`
Purpose: plugin entry that wires settings, tool registries, Gemini chat, page registration, and sidebar navigation for AI chat. Key symbols: static settings (`tokenSetting`, `promptSetting`, `thoughtsSetting`, `showTokensSetting`, `modelNameSetting`), custom file-input renderer for prompt upload, and `trace.pages.registerPage(...)`. Dependencies/integration: depends on `QueryPagePlugin`, `ToolRegistry`, `registerTraceTools`, `registerUiTools`, and `GeminiChat`. Risks/study notes: API token is stored as a plain string setting; chat history persists for the lifetime of the trace page instance and is not reset automatically.
