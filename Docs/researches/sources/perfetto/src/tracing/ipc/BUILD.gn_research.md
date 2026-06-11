# Research: sources/perfetto/src/tracing/ipc/BUILD.gn

Source group: `group-007554-2e256417828f`
Grouped report: `Docs/researches/groups/group-007554-2e256417828f_research.md`

## `sources/perfetto/src/tracing/ipc/BUILD.gn`
- Purpose: GN build definition for shared IPC tracing infrastructure under `src/tracing/ipc`.
- Important configuration:
  - `assert(enable_perfetto_ipc)`: IPC code is only built when enabled.
  - No umbrella `ipc` target by design; consumers must explicitly depend on producer/consumer/service to avoid link bloat.
  - `source_set("common")`: shared memory and socket-selection code (`memfd`, `posix_shared_memory`, Windows shared memory, `default_socket` dependency).
  - `source_set("default_socket")`: exports runtime default socket helpers.
  - `perfetto_unittest_source_set("unittests")`: only `posix_shared_memory_unittest.cc`.
- Dependencies:
  - Core tracing headers, IPC headers, base library, `../core`, and test support/GTest for unittests.
- Integration role:
  - Supplies the reusable low-level pieces used by producer, consumer, and service IPC targets defined in sibling directories.
- Risks:
  - Platform-specific source inclusion is centralized here; build breakage can happen if feature flags and per-file `#if`s drift apart.
- Study notes:
  - Use this file to understand target boundaries: common transport utilities live here, endpoint-specific client/service code lives under `consumer/`, `producer/`, `service/`.
