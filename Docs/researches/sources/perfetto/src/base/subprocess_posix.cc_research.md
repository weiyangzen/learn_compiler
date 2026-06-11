# Research: sources/perfetto/src/base/subprocess_posix.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/subprocess_posix.cc`
POSIX backend for `Subprocess`: `fork`/`exec`, fd remapping, environment/argv setup, optional test entrypoint, nonblocking stdin/stdout pipe handling, `wait4` resource accounting, timeout polling, and signal-based termination. Dependencies include POSIX process APIs, `Pipe`, `time`, logging, and build flags for Linux/Android/Apple/FreeBSD/QNX. Major risks/study points: child path must avoid heap allocation after `fork`, fd-closing loop is fixed at `0..511`, stdout and stderr are merged into one pipe, stdin writer intentionally keeps the read end open in parent to avoid `SIGPIPE`, and async process-exit detection depends on the helper thread plus pipe protocol.
