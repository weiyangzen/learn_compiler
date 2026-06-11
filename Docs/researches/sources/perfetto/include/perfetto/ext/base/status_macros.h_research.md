# Research: sources/perfetto/include/perfetto/ext/base/status_macros.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/status_macros.h`
Purpose: convenience macros for propagating `Status` / `StatusOr` failures. Important symbols: `RETURN_IF_ERROR` and `ASSIGN_OR_RETURN`. Integration role: intended for terse error plumbing in functions returning `base::Status`. Risks/study: macros use `__LINE__`-based temporaries and move the value out of `StatusOr`; they are simple but rely on expression return types matching expectations.
