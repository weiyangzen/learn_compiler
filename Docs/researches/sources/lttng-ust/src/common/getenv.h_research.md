# Research: sources/lttng-ust/src/common/getenv.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/getenv.h`
- Public-internal contract for the filtered environment cache.
- Exposes hidden-visibility `lttng_ust_getenv()` and `lttng_ust_getenv_init()`.
- The header comment explains the design constraint: internal library threads may race with app `setenv()`, so all lttng-ust env reads should go through this cache.
- Integration is simple but foundational; adding new env vars should happen by extending `getenv.c` rather than bypassing this API.
