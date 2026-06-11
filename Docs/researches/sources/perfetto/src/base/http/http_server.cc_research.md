# Research: sources/perfetto/src/base/http/http_server.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/http/http_server.cc`
- Purpose: small in-process HTTP/WebSocket server built on `UnixSocket`, with request parsing, CORS/origin filtering, keepalive, and RFC6455 handshake/frame handling.
- Important symbols: `HttpServer`, `HttpServerConnection`, `HttpRequest`, `HttpRequestHandler`; limits `kMaxPayloadSize` = 64 MiB and `kMaxRequestSize`; WebSocket opcodes and GUID constant.
- Dependencies: `UnixSocket`, `TaskRunner`, `PagedMemory`, `StringView`, string helpers, `Base64Encode`, `SHA1Hash`, endian helpers, Perfetto logging/check macros.
- Integration role: accepts TCP connections, buffers reads into page-backed memory, parses either HTTP requests or WebSocket frames, then delegates to `req_handler_->OnHttpRequest`, `OnWebsocketMessage`, and `OnHttpConnectionClosed`.
- Risks: parser is intentionally minimal and assumes simple header formatting (`name: value`, `col + 2`), ignores chunked transfer encoding, treats fragmented WebSocket messages as independent chunks, and mutates in-place receive buffer with `memmove`.
- Study notes: `UpgradeToWebsocket` enforces allowed origin, version `13`, 24-byte base64 nonce, and emits `Sec-WebSocket-Accept`; `SendResponseHeaders` auto-manages `Connection` and CORS headers; localhost special-cases dual IPv4/IPv6 bind.
