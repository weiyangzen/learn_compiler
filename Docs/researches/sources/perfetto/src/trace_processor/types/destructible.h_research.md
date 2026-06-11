# Research: sources/perfetto/src/trace_processor/types/destructible.h

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/types/destructible.h`
- Purpose: tiny polymorphic base used when the context must own tracker-like objects without depending on their concrete type.
- Important symbols: `class Destructible { virtual ~Destructible(); }`.
- Dependencies/integration: referenced by `TraceProcessorContext` for storage-minimal / storage-full splits; comments explicitly say some trackers are only available in fuller builds.
- Risks/study notes: this is a type-erasure/lifetime tool only; all typed access must happen through subclass-specific helpers elsewhere.
