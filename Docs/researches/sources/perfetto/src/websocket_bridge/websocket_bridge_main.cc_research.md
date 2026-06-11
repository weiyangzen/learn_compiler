# Research: sources/perfetto/src/websocket_bridge/websocket_bridge_main.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/websocket_bridge/websocket_bridge_main.cc`
Dedicated `main()` wrapper that calls `perfetto::WebsocketBridgeMain`. Its role is purely linkage/packaging so other binaries can reference bridge logic without duplicate `main`.
