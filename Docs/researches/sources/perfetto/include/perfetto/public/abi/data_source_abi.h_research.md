# Research: sources/perfetto/include/perfetto/public/abi/data_source_abi.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/abi/data_source_abi.h`
- Purpose: core C ABI for defining, registering, iterating, and tracing Perfetto data sources.
- Key symbols: opaque impl structs (`PerfettoDsImpl`, `PerfettoDsTracerImpl`, etc.); lifecycle callbacks (`OnSetup`, `OnStart`, `OnStop`, `OnDestroy`, `OnFlush`); custom TLS/incremental state hooks; registration/configuration functions; trace iteration and packet begin/end APIs.
- Dependencies/integration: depends on export macros, atomics, and `stream_writer_abi.h`; this is the ABI layer wrapped by `public/data_source.h` and track-event low/high-level APIs.
- Risks/study notes: many callbacks may run on arbitrary threads; stop/flush callbacks warn against blocking and expose explicit postpone/complete protocol; instance-lock APIs require strict acquire/release pairing; ABI is opaque so struct layout stability matters only for exposed iterator/field structs.
