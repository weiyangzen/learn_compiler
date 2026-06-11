# Research: sources/lttng-tools/src/common/random.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/random.hpp`
- Purpose: declaration header for the random-seed API and its custom exception type.
- Important symbols: `lttng::random::seed_t`, `production_error`, `produce_true_random_seed()`, `produce_best_effort_random_seed()`.
- Dependencies: `exception.hpp`, `<string>`, `<cstddef>`.
- Integration role: small public surface for callers that need either strict or best-effort seed production.
- Risks/study notes: comments are explicit about blocking/non-blocking expectations, which matter because the implementation has platform-dependent behavior.
