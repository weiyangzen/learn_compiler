# Research: sources/lttng-tools/src/common/random.cpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/random.cpp`
- Purpose: random-seed generation with tiered fallbacks: non-blocking true randomness when available, `/dev/urandom`, then pseudo-random synthesis from clocks/pid/hostname.
- Important symbols: platform-specific `getrandom_nonblock()`, `produce_pseudo_random_seed()`, `produce_random_seed_from_urandom()`, `lttng::random::production_error`, `produce_true_random_seed()`, `produce_best_effort_random_seed()`.
- Dependencies: error/format helpers, hashing utilities, stream descriptors, time/readwrite utilities, libc/syscall/random APIs, and `LTTNG_HOST_NAME_MAX`.
- Integration role: central entropy source for components that need seeds without duplicating platform-detection code.
- Risks/study notes: `produce_best_effort_random_seed()` appears to call `produce_random_seed_from_urandom()` without returning its result, so it falls through to the pseudo-random fallback even when `/dev/urandom` succeeds; the manual `syscall(SYS_getrandom, ...)` fallback also appears to overwrite `errno` incorrectly on failure.
