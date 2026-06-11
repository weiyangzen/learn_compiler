# Research: sources/perfetto/ui/src/frontend/rpc_http_dialog.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/rpc_http_dialog.ts`
- Purpose: probes external `trace_processor --httpd`, then drives user choice between matched UI, mismatched RPC, builtin WASM, or preloaded-trace reuse.
- Key symbols/config: `CURRENT_API_VERSION`, `checkHttpRpcConnection()`, dialog enums/results, `isVersionAvailable()`, `navigateToVersion()`, message builders for prompt/incompatibility/version mismatch.
- Dependencies/integration: `HttpRpcEngine.checkConnection()`, `AppImpl.instance.httpRpc`, generated `VERSION`, protobuf `StatusResult`, and modal UI.
- Risks/study notes: version probing uses a 1s fetch timeout and silent undefined fallback; control flow mutates global engine mode and may redirect whole page; compatibility checks are split between version code and RPC API version.
