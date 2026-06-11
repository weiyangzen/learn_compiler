# Research: sources/lttng-tools/tests/regression/kernel/Makefile.am

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/kernel/Makefile.am`
- Kernel regression subtree build file.
- Lists kernel test scripts in `EXTRA_DIST` and builds the `select_poll_epoll` helper from `select_poll_epoll.cpp`, linking `libcommon-lgpl` and `popt`.
- Notable configuration is `-fno-stack-protector` for `select_poll_epoll`, matching the source’s intentional overflow/stack-smash scenarios.
- Integration role is packaging both Python/shell validators and the compiled syscall-exerciser used by trace-format/kernel instrumentation tests.
