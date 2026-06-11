# Research: sources/perfetto/include/perfetto/ext/base/http/http_server.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/http/http_server.h`
Purpose: declares a small async HTTP/WebSocket server built on `UnixSocket` and `TaskRunner`. Important symbols: `HttpRequest`, `WebsocketMessage`, `HttpServerConnection`, `HttpRequestHandler`, and `HttpServer`; request header storage is fixed at `kMaxHeaders = 32`, and request/body/header string views borrow connection `rxbuf` memory only during callbacks. Dependencies/integration: uses `PagedMemory`, `StringView`, and socket event callbacks to parse HTTP requests, CORS preflight, and WebSocket frames. Risks/study: lifetime of parsed views is callback-scoped, WebSocket fragmentation preserves only byte stream semantics, and keepalive/CORS/origin checks are stateful and easy misuse points.
