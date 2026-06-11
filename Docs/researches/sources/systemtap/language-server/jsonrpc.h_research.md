# Research: sources/systemtap/language-server/jsonrpc.h

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/language-server/jsonrpc.h`
**Purpose:** Declares the JSON-RPC object model, error wrapper, header format, and connection class used by the language server. **Important symbols:** `LSPErrCode`, `jsonrpc_error`, `jsonrpc_header`, `jsonrpc_request`, `jsonrpc_response`, and `jsonrpc_connection`; also provides json-c stubs when unavailable. **Dependencies/integration:** Used throughout the language server for request parsing, response assembly, and typed LSP payload helpers. **Risks/study notes:** `jsonrpc_request` does not visibly initialize all fields before parse, string ids are coerced through `atoi` (losing arbitrary JSON-RPC string ids), and the no-json-c path preserves interfaces but not meaningful semantics.
