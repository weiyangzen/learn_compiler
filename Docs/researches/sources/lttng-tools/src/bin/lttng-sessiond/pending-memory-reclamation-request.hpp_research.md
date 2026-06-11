# Research: sources/lttng-tools/src/bin/lttng-sessiond/pending-memory-reclamation-request.hpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/pending-memory-reclamation-request.hpp`

Purpose: public declaration of the thread-safe registry for pending memory reclamation requests.

Important symbols/configuration:
- `pending_memory_reclamation_registry::token_t = uint64_t`.
- `create_request()`, `allow_completion()`, `consumer_completed()`, `cancel_request()`.
- `_pending_requests` is `unordered_map<token_t, unique_ptr<pending_memory_reclamation_request>>`.
- Global singleton `the_pending_memory_reclamation_registry`.

Dependencies:
- `session.hpp` because requests retain a session reference.
- `common/make-unique.hpp`, STL mutex/function containers.

Integration role:
- Gives other sessiond subsystems a single rendezvous point for reclaim request bookkeeping and completion ordering.

Risks:
- Thread safety is only at registry level; session-level side effects still depend on correct session lock usage by callers/callbacks.
- No API for bulk cancellation on session destruction is shown here; that coordination must exist elsewhere if needed.

Study notes:
- Header comments explain the race it prevents: completion must not overtake the initial client response.
