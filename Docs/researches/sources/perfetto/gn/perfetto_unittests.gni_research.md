# Research: sources/perfetto/gn/perfetto_unittests.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/perfetto_unittests.gni`
Assembles unit-test target lists by subsystem (`base`, `profiling`, `tracing`, `trace_processor`, `misc`) and defines `perfetto_generate_unittests` to build subset binaries plus an aggregate test binary. The interesting logic is heavily conditional on platform and feature flags, especially IPC, platform services, heapprofd, trace processor, and embedder mode. Study note: this file is a maintenance-heavy test manifest; misclassification or omission can silently reduce coverage.
