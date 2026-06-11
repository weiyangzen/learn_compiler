# Research: sources/perfetto/src/tracing/ipc/default_socket.cc

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/ipc/default_socket.cc`
- Purpose: chooses default producer/consumer/relay socket endpoints based on platform and environment.
- Important symbols:
  - `UseRunPerfettoBaseDir()`: on Linux, prefers `/run/perfetto/` over `/tmp` if accessible.
  - `GetProducerSocket()` / `GetConsumerSocket()`: environment override first, then platform defaults.
  - `GetRelaySocket()`: optional relay socket from env var or Android system property.
  - `TokenizeProducerSockets(...)`: comma-splits producer socket list.
- Dependencies:
  - Build config, env access, Android property helper, string splitting, `access(2)` on Unix-like platforms.
- Integration role:
  - Shared by IPC producer/consumer connection factories to determine service endpoints without hard-coding call sites.
- Risks:
  - Runtime behavior depends on global environment and filesystem accessibility.
  - Chromium sandbox special-case treats `EPERM` like “unavailable” for `/run/perfetto`.
- Study notes:
  - This file explains the socket names used by the integration test and by default IPC initialization on each platform.
