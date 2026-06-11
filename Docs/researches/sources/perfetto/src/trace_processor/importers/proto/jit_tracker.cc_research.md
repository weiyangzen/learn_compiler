# Research: sources/perfetto/src/trace_processor/importers/proto/jit_tracker.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/jit_tracker.cc`
- Purpose: creates and registers `JitCache` instances for JITted code ranges per process.
- Key symbols: `JitTracker::CreateJitCache`.
- Dependencies/integration: inserts `JitCache` into an `AddressRangeMap`, then registers that range with `MappingTracker` so stack frame lookups can resolve into JIT metadata.
- Risks/study notes: overlapping JIT cache ranges are treated as impossible and enforced with `PERFETTO_CHECK`; comments note overlap handling would be complex and intentionally unsupported.
