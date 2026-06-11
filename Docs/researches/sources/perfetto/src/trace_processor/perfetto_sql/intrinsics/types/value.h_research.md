# Research: sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/value.h

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/value.h`
- Purpose: core scalar variant used by several intrinsic container types.
- Important symbols: `using Value = std::variant<std::monostate, int64_t, double, std::string>` and `ValueIndex<T>()`.
- Dependencies: STL variant/string.
- Integration role: normalizes scalar payload handling for row/struct containers.
- Risks/study notes: supported types are intentionally narrow; `ValueIndex` enforces this via `static_assert`, so adding new scalar kinds is an ABI/API change across all containers.
