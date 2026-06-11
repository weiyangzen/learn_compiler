# Research: sources/systemtap/language-server/jsonrpc.cxx

Source group: `group-007651-8e8ce225964e`
Grouped report: `Docs/researches/groups/group-007651-8e8ce225964e_research.md`

## `sources/systemtap/language-server/jsonrpc.cxx`
**Purpose:** Low-level stdio JSON-RPC transport for the language server. **Important symbols:** `_read_header_line`, `_read_header`, `wait_for_request`, `get_request`, `_write_header_line`, and `send_response`; when `HAVE_JSON_C` is false, this TU provides do-nothing fallback definitions for json-c APIs. **Dependencies/integration:** Speaks LSP framing (`Content-Length`, `Content-Type`) over file descriptors and constructs `jsonrpc_request`/`jsonrpc_response` objects defined in `jsonrpc.h`. **Risks/study notes:** Error handling is mostly fatal/exceptional, `select()` return values are ignored, and the no-json-c fallback compiles but effectively disables real JSON behavior; this file is transport-only, not protocol-validation logic.
