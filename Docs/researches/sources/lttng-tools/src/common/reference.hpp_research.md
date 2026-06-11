# Research: sources/lttng-tools/src/common/reference.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/reference.hpp`
- Purpose: move-only RAII wrapper around a borrowed object reference plus custom cleanup action.
- Important symbols: `lttng::non_copyable_reference`, `make_non_copyable_reference()`, and the expectation that `CustomDeleter` expose a nested callable `deleter` type.
- Dependencies: `common/macros.hpp`, `<algorithm>`, `<utility>`.
- Integration role: useful where code wants “reference semantics with scoped cleanup” rather than ownership via `unique_ptr`.
- Risks/study notes: destructor always invokes the custom deleter unless `release()`/`reset()` has cleared the reference; move operations transfer cleanup responsibility; this is cleanup-oriented, not lifetime-owning, so misuse against shorter-lived referents would dangle immediately.
