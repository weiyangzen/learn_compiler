# Research: sources/perfetto/ui/src/plugins/com.google.PerfettoMcp/gemini_client.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.google.PerfettoMcp/gemini_client.ts`
Purpose: minimal Gemini REST/SSE client with function-calling loop and incremental event streaming. Key symbols: `GeminiChat`, `ChatEvent`, `MAX_TOOL_ROUNDS`, `sendMessage()`, and `stream()`. Dependencies/integration: depends on `ToolRegistry` for local tool calls and `zodToGeminiSchema()` for Gemini function declarations. Risks/study notes: tool responses are flattened to joined text; SSE parser ignores malformed/partial payloads; no explicit handling of `finishReason`; all requests enable thoughts with unlimited `thinkingBudget: -1`.
