# Research: sources/perfetto/src/trace_processor/importers/etm/etm_v4_decoder.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/etm_v4_decoder.h`
Purpose: declares the ETM decoder wrapper and its delegate callback contract. Public operations are `Create`, `Reset`, `Data`, `Flush`, and `Eot`.
Integration: isolates OpenCSD object graph and error handling from higher ETM code. Study note: delegate receives both raw `OcsdTraceElement` and resolved `MappingVersion*`, so downstream code does not need to repeat mapping lookups.
