# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-sigbus.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-sigbus.hpp`
- Purpose: declares the SIGBUS handler shim with a no-op fallback when UST ctl support is absent.
- Important symbols: `lttng_ust_handle_sigbus(void *address)`.
- Dependencies/integration: compile-time `HAVE_LIBLTTNG_UST_CTL` gate mirrors the `.cpp` implementation.
- Risks/study notes: fallback silently ignores SIGBUS addresses, so any caller expecting real recovery semantics must ensure the UST-enabled build path.
