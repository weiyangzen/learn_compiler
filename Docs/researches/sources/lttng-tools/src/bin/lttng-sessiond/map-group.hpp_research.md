# Research: sources/lttng-tools/src/bin/lttng-sessiond/map-group.hpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/map-group.hpp`
- Purpose: provides a generic container for domain-specific map/counter partitions plus exceptions for invalid element access.
- Important symbols: `element_value` stores signed value plus overflow/underflow flags; template `map::group<MapHandleType>` owns `map` instances carrying optional CPU ids and per-domain handles; `element_index_out_of_range` and `element_invalid_cpu` model tracer-reported access errors.
- Dependencies/configuration: uses `nonstd::optional`, `unique_ptr`, `make_unique`, and common exception types.
- Integration role: reusable base for kernel/UST map-group implementations, separating shared partition bookkeeping from domain-specific handle types.
- Risks/study notes: `add_map()` and `_add_map()` are the only mutation points shown; CPU semantics are intentionally encoded via optional CPU id, so callers must interpret “unset” as shared/per-channel allocation.
