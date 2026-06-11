# Research: sources/lttng-tools/src/common/pipe.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/pipe.hpp`
- Purpose: declaration of the `lttng_pipe` abstraction and inline state/fd accessors.
- Important symbols: `enum lttng_pipe_state`, `struct lttng_pipe`, `uptr` alias, `lttng_pipe_is_read_open()`, `lttng_pipe_is_write_open()`, `lttng_pipe_get_readfd()`, `lttng_pipe_get_writefd()`, and public open/read/write/close/release functions.
- Dependencies: `common/macros.hpp`, `common/make-unique-wrapper.hpp`, pthread/sys types.
- Integration role: shared interface for code that needs POSIX pipes but wants state tracking and RAII support from C++.
- Risks/study notes: read/write state is separate from raw fd validity, so callers should prefer the helpers rather than inspecting `fd[]` directly.
