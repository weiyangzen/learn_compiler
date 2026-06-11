# Research: sources/perfetto/src/trace_processor/core/util/slab.h

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/util/slab.h`
Purpose: aligned owning block for trivially constructible/destructible elements. `Slab<T>::Alloc` returns aligned storage; the type is move-only and exposes raw pointer access, size, iterators, and indexed access.

Dependencies: aligned allocation utilities and compiler macros. Integration role: foundational buffer abstraction underneath `FlexVector`, tree column storage, register payloads, and prefix-popcount caches. Risks: no bounds checks except whatever callers add; data is uninitialized after allocation. Study notes: this is effectively the repo’s primitive for “plain old aligned heap memory with size metadata”.
