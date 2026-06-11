# Research: sources/mold/third-party/tbb/test/conformance/conformance_concurrent_queue.cpp

Source group: `group-007414-72e1ba9548ad`
Grouped report: `Docs/researches/groups/group-007414-72e1ba9548ad_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_queue.cpp`
- Purpose: very broad conformance suite for `concurrent_queue` and `concurrent_bounded_queue`, including constructors, emptiness/fullness, capacity, clear, iterators, copy/move, push/pop concurrency, exception safety, abort semantics, `emplace`, CTAD, allocator interactions, and support for minimal object types.
- Important symbols/config: custom wrappers (`ConcQWithCapacity`, `ConcQWithSizeWrapper`, `ConcQPushPopWrapper`) expose size/capacity helpers for testing; `Body<CQ,T>` and `TestPushPop` drive heavy concurrent push/pop validation; several custom value types (`Bar`, `BarEx`, `FooEx`, `MinimalisticObject`) probe lifecycle and exception edges.
- Dependencies: `oneapi/tbb/concurrent_queue.h`, `cache_aligned_allocator`, many common allocator/move/comparison helpers, and native parallel utilities.
- Integration role: this is the main executable specification for both unbounded and bounded queue variants, especially around blocking/nonblocking behavior, signed size semantics for bounded queues, and move/allocator behavior after container transfer.
- Risks/study notes: several tests target historically tricky semantics: negative size while consumers block, `abort()` waking blocked producers/consumers, move assignment with equal vs unequal allocators, iterator behavior via `unsafe_begin/end`, and exception consistency during push/pop. This file is dense and worth studying in functional clusters rather than top-to-bottom.
