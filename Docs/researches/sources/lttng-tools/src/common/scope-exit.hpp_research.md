# Research: sources/lttng-tools/src/common/scope-exit.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/scope-exit.hpp`
- Purpose: small RAII helper to execute a `noexcept` callable when leaving scope.
- Important symbols: `lttng::scope_exit`, `make_scope_exit()`, and `details::is_invocation_noexcept`.
- Dependencies: `<utility>` and type traits via transitive includes.
- Integration role: localized cleanup/rollback utility for exception-safe code without introducing larger ownership helpers.
- Risks/study notes: the `static_assert` requiring a `noexcept` callable is the key contract; move construction transfers the armed state and disarms the source to avoid double execution.
