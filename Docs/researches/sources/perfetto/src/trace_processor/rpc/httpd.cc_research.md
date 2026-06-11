# Research: sources/perfetto/src/trace_processor/rpc/httpd.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/rpc/httpd.cc`
Purpose: implements the HTTP/WebSocket RPC server wrapper around `Rpc`. Important symbols are `Httpd`, `SendRpcChunk`, endpoint handlers for `/status`, `/websocket`, legacy `/rpc`, `/parse`, `/query`, metrics/metatrace endpoints, and the help page on `/`; default CORS origins are hardcoded. Dependencies are the base HTTP server/task runner stack, `Rpc`, and protobuf result types. Integration role is the native-server frontend used by Perfetto UI and legacy Python clients. Risks/study: request-order checking uses a static `last_req_id` across requests, only CORS is enforced here, and much of the REST surface is explicitly legacy.
