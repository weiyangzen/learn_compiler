# Research: sources/perfetto/src/trace_processor/importers/etm/types.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/types.h`
Purpose: `Configuration` wrapper that stores either `EtmV4Config` or `ETEConfig` in a `std::variant` while exposing a common `etm_v4_config()` view. This makes OpenCSD config objects storable as `Destructible` trace-storage payloads.
Integration: used by auxtrace-info parsing, ETM storage, and decoder initialization. Study note: the accessor relies on both variant alternatives being usable as `EtmV4Config` references.
