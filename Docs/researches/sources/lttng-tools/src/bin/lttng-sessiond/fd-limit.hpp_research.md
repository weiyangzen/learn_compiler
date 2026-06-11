# Research: sources/lttng-tools/src/bin/lttng-sessiond/fd-limit.hpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/fd-limit.hpp`
- Purpose: declares fd-throttling enum and API.
- Important symbols: `lttng_fd_type` currently only exposes `LTTNG_FD_APPS`; functions `lttng_fd_get`, `lttng_fd_put`, `lttng_fd_init`.
- Dependencies: none beyond standard C/C++ inclusion.
- Integration role: public handle for the simple quota mechanism in `fd-limit.cpp`.
- Risks: enum extensibility requires keeping `fd_threshold` table in sync manually.
- Study notes: tiny but relevant in resource-exhaustion paths.
