# Research: sources/mold/third-party/zstd/contrib/pzstd/ErrorHolder.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/ErrorHolder.h`
- Purpose: cross-thread error latch for the pzstd pipeline, allowing exactly one error message to win and trigger graceful shutdown.
- Important symbols/deps: `std::atomic<bool> error_`, `setError()`, `check()`, `getError()`; no external pzstd deps.
- Risks/study notes: `message_` is not independently synchronized, relying on the single-winner pattern and later observation after the atomic flag trips. `getError()` clears `error_`, so repeated consumers must coordinate or they can lose the stored message.
