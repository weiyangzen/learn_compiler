# Research: sources/systemtap/language-server/stap-language-server.h

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/language-server/stap-language-server.h`
**Purpose:** Public header for the language server’s JSON helper wrapper, workspace/document model, method dispatch framework, and completion handler declaration. **Important symbols:** `TextDocumentSyncKind`, `lsp_object`, `document`, `workspace`, `language_server`, `lsp_method`, and `lsp_method_text_document_completion`. **Dependencies/integration:** Bridges json-c payloads to typed helper methods and exposes parser/session-backed document registration and update APIs used by the `.cxx` files. **Risks/study notes:** `lsp_object` is a thin convenience layer with little type validation beyond key existence; ownership of `json_object*`, `document*`, and AST nodes is mostly manual and worth tracking carefully.
