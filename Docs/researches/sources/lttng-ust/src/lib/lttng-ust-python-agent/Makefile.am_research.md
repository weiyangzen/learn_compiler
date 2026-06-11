# Research: sources/lttng-ust/src/lib/lttng-ust-python-agent/Makefile.am

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-python-agent/Makefile.am`
Build rules for the Python-agent tracepoint provider library. It always builds the native provider independently of Python package availability and links against `liblttng-ust.la`; study note: the soname intentionally follows the main library versioning scheme.
