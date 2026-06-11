# Research: sources/lttng-tools/src/common/daemonize.hpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/daemonize.hpp`
- Purpose: public declaration and contract for daemonization helper used by LTTng daemons.
- Important symbols: `int lttng_daemonize(pid_t *child_ppid, int *completion_flag, int close_fds);` plus comments describing parent/child handshake semantics.
- Dependencies/integration/risks: includes only `unistd.h` and common macros; API assumes caller provides shared `completion_flag` and understands that successful parent path exits the process.
