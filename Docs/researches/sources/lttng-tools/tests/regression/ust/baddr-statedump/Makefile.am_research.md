# Research: sources/lttng-tools/tests/regression/ust/baddr-statedump/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/baddr-statedump/Makefile.am`
- Purpose: builds the `prog` test binary and produces stripped/debug-linked variants to exercise build-id and debug-link statedump events.
- Important symbols/configuration: `prog.debug` uses `objcopy --only-keep-debug`; `prog.strip` copies `prog`, strips debug info, and adds a GNU debuglink; `CLEANFILES` removes generated binaries.
- Dependencies/integration: requires `OBJCOPY`, `UST_LIBS`, and `DL_LIBS`; copies the Python test and README for out-of-tree execution.
- Risks/study notes: this is binary-tooling-heavy: correct `objcopy` behavior is part of the test input, not just build plumbing. If toolchain debuglink behavior changes, the runtime test may fail even if tracing is correct.
