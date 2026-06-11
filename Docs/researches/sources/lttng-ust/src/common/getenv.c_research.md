# Research: sources/lttng-ust/src/common/getenv.c

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/getenv.c`
- Implements cached, filtered environment-variable access for liblttng-ust, avoiding unsafe direct `getenv()` use from internal threads and constructors.
- Important data is `lttng_env[]`, which whitelists known variables and tags them `LTTNG_ENV_SECURE` vs `LTTNG_ENV_NOT_SECURE`; secure ones are refused for setuid/setgid binaries.
- `lttng_ust_getenv_init()` is lazy, mutex-protected initialization with explicit memory barriers around `lttng_ust_getenv_is_init`; `lttng_ust_getenv()` only returns cached entries for declared keys.
- Depends on pthreads, libc env APIs, URCU memory-order helpers, and logging. Risk: the cache never refreshes after init, so later `setenv()` changes are intentionally ignored.
