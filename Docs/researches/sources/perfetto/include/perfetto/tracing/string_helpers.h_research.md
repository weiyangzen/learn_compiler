# Research: sources/perfetto/include/perfetto/tracing/string_helpers.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/string_helpers.h`
- Purpose: explicit wrappers for static vs dynamic strings used in trace arguments and event names.
- Important symbols: `StaticString`, `DynamicString`, `internal::GetStaticString` overloads.
- Dependencies/integration: used by event-name validation, traced-value serialization, and dictionary/debug-annotation APIs.
- Risks/study notes: `DynamicString(const char*)` computes length at runtime and DCHECKs non-null; callers choose wrapper type to control interning/copy behavior and avoid dangling pointers.
