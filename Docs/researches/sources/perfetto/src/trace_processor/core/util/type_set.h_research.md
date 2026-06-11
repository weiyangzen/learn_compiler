# Research: sources/perfetto/src/trace_processor/core/util/type_set.h

Source group: `group-007501-c085c3be97d0`
Grouped report: `Docs/researches/groups/group-007501-c085c3be97d0_research.md`

## `sources/perfetto/src/trace_processor/core/util/type_set.h`
- Purpose: compact type-tag set/hierarchy utility that stores one active tag from a compile-time list and supports checked upcasts/downcasts between related `TypeSet`s.
- Important symbols: `TypeSet<Ts...>`, `Contains`, `Is`, `IsAnyOf`, `Upcast`, `TryDowncast`, `GetTypeIndex`, `VariantTypeAtIndex`, and private compile-time mapping helpers.
- Dependencies: standard type-traits/variant/optional utilities plus `perfetto/base/logging.h` for `PERFETTO_CHECK`/`PERFETTO_DCHECK`.
- Integration role: a 4-byte runtime discriminator for schema/type-tag systems where `std::variant` storage would be wasteful and only the active type identity matters.
- Risks: comments say all types must be unique, but no explicit static assertion enforces uniqueness in visible code; duplicate tags would break index semantics. `TypeSet()` is deleted, so every instance must be explicitly initialized with a valid tag.
- Study notes: `Upcast` is compile-time validated by checking all source tags exist in target; `TryDowncast` is runtime-checked via a precomputed mapping array. `VariantTypeAtIndex` is a useful bridge when variant ordering mirrors `TypeSet` ordering.
