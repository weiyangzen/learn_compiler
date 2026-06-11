# Research: sources/mold/lib/atomics.h

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/atomics.h`
- Purpose: relaxed-default wrapper around `std::atomic`.
- Important symbols: template `Atomic<T>`, relaxed `store/load`, operator overloads, `test_and_set` fast-path optimization.
- Dependencies/integration: widely used in `lib.h` for counters, hash map slots, HyperLogLog buckets, etc.
- Risks/study notes: defaulting everything to `memory_order_relaxed` is a deliberate performance choice and only safe because higher-level algorithms add explicit acquire/release where needed.
