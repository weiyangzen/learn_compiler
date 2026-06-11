# Research: sources/perfetto/src/trace_processor/importers/proto/jit_tracker.h

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/jit_tracker.h`
- Purpose: declares the small tracker responsible for per-process JIT range registration.
- Key symbols: `CreateJitCache`, `caches_`, private `InternUnknownFrame` declaration.
- Dependencies/integration: depends on `AddressRange`, `JitCache`, `TraceProcessorContext`, `StackProfileTracker`/mapping infrastructure.
- Risks/study notes: `InternUnknownFrame` is declared but not implemented in the visible subset, so this header exposes a broader intended role than the current `.cc` shows.
