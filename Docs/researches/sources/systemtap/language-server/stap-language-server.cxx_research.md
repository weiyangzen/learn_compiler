# Research: sources/systemtap/language-server/stap-language-server.cxx

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/language-server/stap-language-server.cxx`
**Purpose:** Implements the actual LSP server loop, workspace/document synchronization, and request handlers for initialize/shutdown/open/change/close/completion. **Important symbols:** `transcribe_functions_and_globals`, `pass_1`, `document::{get_last_code_block,register_code_block,register_code_blocks,apply_change}`, `workspace`, `language_server`, and `lsp_method_*` handler classes. **Dependencies/integration:** Reuses the existing SystemTap parser/tapset/session pipeline, preloads library aliases/tapsets on startup, and serves requests over `jsonrpc_connection`. **Risks/study notes:** The document diff/update logic is nontrivial and manual, with many line/column arithmetic paths; the server mutates a shared `systemtap_session`, toggles `language_server_mode`, and manages AST ownership explicitly, so lifecycle bugs and stale pointers are the main areas to inspect.
