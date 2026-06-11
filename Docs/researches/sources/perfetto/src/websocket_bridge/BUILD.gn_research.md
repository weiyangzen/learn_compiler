# Research: sources/perfetto/src/websocket_bridge/BUILD.gn

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/websocket_bridge/BUILD.gn`
GN targets for the websocket bridge. `source_set("lib")` depends on base HTTP/socket support plus default tracing socket selection, and `executable("websocket_bridge")` adds the `main`; this cleanly splits reusable bridge logic from the entrypoint.
