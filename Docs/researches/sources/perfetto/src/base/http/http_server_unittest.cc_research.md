# Research: sources/perfetto/src/base/http/http_server_unittest.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/http/http_server_unittest.cc`
- Purpose: end-to-end tests for HTTP server behavior using real sockets and `TestTaskRunner`.
- Important symbols: `MockHttpHandler`, helper client `HttpCli`, fixture `HttpServerTest`.
- Dependencies: `UnixSocketRaw`, gMock, `TestTaskRunner`, string helpers, live loopback connection to port `5127`.
- Integration role: validates request parsing, response formatting, connection-close callbacks, keepalive sequencing, CORS/origin policy, and WebSocket handshake/message exchange.
- Risks/coverage gaps: tests mostly cover happy-path formatting and selected failures; no explicit coverage for malformed headers, oversized bodies, partial frame assembly, or unsupported opcodes.
- Study notes: WebSocket test sends a captured masked text frame and checks binary server responses (`SendWebsocketMessage` uses opcode binary, so reply starts `0x82`).
