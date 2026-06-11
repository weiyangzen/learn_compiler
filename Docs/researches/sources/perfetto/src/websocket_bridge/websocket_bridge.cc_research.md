# Research: sources/perfetto/src/websocket_bridge/websocket_bridge.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/websocket_bridge/websocket_bridge.cc`
Implements a local websocket-to-socket bridge for Perfetto UI or ADB traffic. `WSBridge` accepts websocket handshakes on `/traced` and `/adb`, opens a blocking outbound socket then flips it nonblocking, forwards bytes both ways, and enforces an allowed-origin list from defaults, buildflag config, and `--http-additional-cors-origins`; risks are localhost-only but still security-sensitive CORS policy, silent passthrough of raw bytes, linear websocket lookup by socket, and hardcoded port `8037`.
