# Research: sources/lttng-tools/src/common/pipe.cpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/pipe.cpp`
- Purpose: thread-safe wrapper around unnamed pipes and FIFOs, with independent read/write state, mutex protection, close helpers, and fd release transfer.
- Important symbols: `lttng_pipe_open()`, `lttng_pipe_named_open()`, `lttng_pipe_close()`, `lttng_pipe_destroy()`, `lttng_pipe_read()`, `lttng_pipe_write()`, `lttng_pipe_release_readfd()`, `lttng_pipe_release_writefd()`, plus internal `_pipe_*` helpers.
- Dependencies: `pipe.hpp`, `common/common.hpp`, `fcntl`, `mkfifo`, `close`, `pthread_mutex_*`, and `lttng_read`/`lttng_write`.
- Integration role: gives older C code a safer pipe abstraction with explicit half-close semantics and synchronized concurrent access.
- Risks/study notes: `destroy()` asserts both mutexes are lockable, so calling it while another thread holds a pipe lock is a hard failure; `_pipe_set_flags()` only supports `O_NONBLOCK` and `FD_CLOEXEC`; ownership-transfer helpers mark the side closed by setting fd to `-1`, which callers must honor.
