# Research: sources/perfetto/ui/src/plugins/com.google.PerfettoMcp/chat_page.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.google.PerfettoMcp/chat_page.ts`
Purpose: Mithril chat UI for the Perfetto MCP/Gemini plugin. Key symbols: `ChatPage`, `ChatMessage`, `sendMessage()`, `appendAiText()`, optional thought/token display, and markdown rendering through `markdown-it` plus `m.trust`. Dependencies/integration: consumes a `GeminiChat` stream and trace-scoped settings, renders via `TextInput` and `Button`. Risks/study notes: `toolresult` events are ignored in UI; markdown is rendered as trusted HTML; there is no abort/cancel path for in-flight requests.
