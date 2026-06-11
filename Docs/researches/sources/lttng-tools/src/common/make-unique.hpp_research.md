# Research: sources/lttng-tools/src/common/make-unique.hpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/make-unique.hpp`
- Purpose: backfills a simple `make_unique` utility in namespace `lttng`.
- Important symbols: `template <typename Type, typename... Args> std::unique_ptr<Type> make_unique(Args&&...args)`.
- Dependencies/integration: thin wrapper over `new` and `std::unique_ptr`; likely exists for portability or consistency with older standard-library baselines.
- Risks/study notes: unlike `std::make_unique`, this local helper is always available in project namespace, so name collisions and redundant use in newer code are the only notable concerns.
