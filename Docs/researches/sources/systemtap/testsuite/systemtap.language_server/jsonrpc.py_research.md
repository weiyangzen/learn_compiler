# Research: sources/systemtap/testsuite/systemtap.language_server/jsonrpc.py

Source group: `group-007669-fad796f0189e`
Grouped report: `Docs/researches/groups/group-007669-fad796f0189e_research.md`

## `sources/systemtap/testsuite/systemtap.language_server/jsonrpc.py`
- Purpose: lightweight JSON-RPC 2.0 transport implementation using LSP-style framed messages (`Content-Length` headers plus JSON body).
- Important symbols/configuration: `JSONRPC2ProtocolError`; `ReadWriter` adapter that decodes/encodes UTF-8 around binary streams; `JSONRPC2Connection` with `_msg_buffer`, `_next_id`, `_receive`, `read_message`, `_send`, `write_response`, `write_error`, `send_request`, `send_notification`, and `send_request_batch`; helper `deque_find_and_pop`.
- Dependencies: `json`, `queue`, `threading`, and `collections.deque`; `logging` is imported but unused in this file.
- Integration role: core message transport for the `systemtap.language_server` subtree, handling request/response correlation by JSON-RPC `id` and buffering out-of-order messages.
- Risks: header parsing is strict but narrow: it effectively expects the first header to be `Content-Length` and does not robustly validate alternate header order; `_next_id`, `_send`, and buffered reads are not synchronized for multi-threaded callers; `send_request_batch()` spawns a background thread and explicitly warns that not exhausting the generator leaks that thread; JSON decode and UTF-8 errors bubble directly.
- Study notes: the buffering strategy is the key design point. `read_message(want=...)` keeps unmatched messages in `_msg_buffer`, which is how synchronous request helpers coexist with unrelated notifications or responses arriving out of order.
