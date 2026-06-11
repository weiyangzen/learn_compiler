# Research: sources/perfetto/include/perfetto/ext/base/metatrace.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/metatrace.h`
Purpose: low-overhead tracing of Perfetto’s own execution. Important symbols: global enable state `g_enabled_tags`/`g_enabled_timestamp`, `Record`, static `RingBuffer` with `kCapacity = 4096`, `TraceCounter`, `ScopedEvent`, and convenience macros `PERFETTO_METATRACE_SCOPED` / `PERFETTO_METATRACE_COUNTER`. Dependencies/integration: records are stored in a static ring buffer and drained later by higher layers outside `base/`; thread IDs and boot time come from base utilities. Risks/study: reader/writer protocol is subtle, overruns degrade correctness, timestamps are 48-bit deltas from enable time, and the half-full read-task contract is part of the design.
