# Research: sources/perfetto/src/trace_processor/core/common/value_fetcher.h

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/core/common/value_fetcher.h`
- Interface-like declaration for fetching typed scalar/iterator values from arbitrary indexed sources, plus a fatal dummy implementation.
- Important symbols: `ValueFetcher`, `ErrorValueFetcher`, type constants `kInt64/kDouble/kString/kNull`.
- Dependencies: Perfetto logging.
- Integration role: abstraction boundary for evaluation/interpreter code that needs typed cell access.
- Risks/study notes: base methods are declared but intentionally undefined, so incomplete subclasses fail at link time; `ErrorValueFetcher` uses `static` methods/constants, which suggests CRTP-style/static dispatch rather than virtual polymorphism.
