# Research: sources/perfetto/src/tracing/internal/checked_scope.cc

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/internal/checked_scope.cc`
Purpose: debug-only scope validator that enforces single-active-scope nesting discipline. Parent scopes are deactivated while a child is alive and reactivated on reset/destruction.

Important symbols/config: `CheckedScope` ctor/dtor, `Reset()`, move ctor/assignment, and members `is_active_`, `parent_scope_`, `deleted_`. The implementation is compiled only under `PERFETTO_DCHECK_IS_ON()`.

Integration/risk notes: there is no release-build behavior, so it is purely a developer invariant checker. Move operations deliberately transfer liveness bookkeeping, which is important if these scopes are stored in movable RAII wrappers.
