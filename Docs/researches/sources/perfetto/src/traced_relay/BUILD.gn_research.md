# Research: sources/perfetto/src/traced_relay/BUILD.gn

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced_relay/BUILD.gn`
- Purpose: builds the `traced_relay` executable, its shared library sources, unit tests, and optional integration tests.
- Important configuration: `executable("traced_relay")` around `relay_service_main.cc`; `source_set("lib")` includes relay service and socket relay handler; integration tests gated by `enable_perfetto_integration_tests`.
- Dependencies: traced extension headers, IPC protos/wire protocol, base/socket utilities, relay IPC client support.
- Integration role: isolates relay-specific runtime and tests from main `traced`.
- Risks: relay feature depends on IPC/producer relay components and platform socket support; integration tests are opt-in.
