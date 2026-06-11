# Research: sources/perfetto/src/traced/service/BUILD.gn

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced/service/BUILD.gn`
- Purpose: defines the `traced` executable, its shared `service` implementation, the `builtin_producer` component, and unit tests.
- Important configuration: `executable("traced")` is a tiny shell around `libperfetto`; optional zlib compressor dep; Android/tree comments explain binary-size and in-tree behavior; abseil/protobuf-lite assertions constrain dependency closure.
- Dependencies: `libperfetto`, traced extension headers, tracing core/service/ipc, base, config Android zero protos.
- Integration role: separates entrypoint (`main.cc`) from reusable service logic and built-in producer logic used by tests.
- Risks: build behavior is feature-flag heavy (`enable_perfetto_zlib`, `enable_perfetto_re2`, standalone/generator modes), so target contents vary materially by config.
