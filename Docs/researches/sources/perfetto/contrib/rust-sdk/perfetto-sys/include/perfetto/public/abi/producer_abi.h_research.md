# Research: sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/producer_abi.h

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/producer_abi.h`
C ABI for producer/backend initialization and trigger activation. Important symbols are `PerfettoProducerBackendInitArgs*`, setters like `PerfettoProducerBackendInitArgsSetShmemSizeHintKb`, system/in-process init functions, and `PerfettoProducerActivateTriggers`. Integration role is global backend setup before emitting trace data.
