# Research: sources/perfetto/ui/src/chrome_extension/devtools_socket.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/chrome_extension/devtools_socket.ts`
`LikeSocket` adapter exposing `chrome.debugger` as a JSON-RPC transport for `noice-json-rpc`. It tracks attach state, forwards debugger events as JSON-RPC notifications, turns commands into `sendCommand()` calls, and notifies open/close listeners. Risks: callback types are loose `Function`, `removeListener()` is unimplemented, and error handling for `sendCommand()` results is minimal.
