# Research: sources/lttng-tools/tests/regression/ust/python-logging/test_python_logging.in

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/python-logging/test_python_logging.in`
Purpose: large shell regression harness for Python logging agent support, spanning enable/disable semantics, loglevel-only rules, filters, multi-session behavior, wildcard disable patterns, trigger notify action, and `LTTNG_UST_*_PATH` separator handling. It is the central behavioral test for Python event-rule plumbing.
Study notes: key dependencies are generated configure substitutions (`@PYTHON2_AGENT@`, `@RUN_PYTHON_AGENT_TEST@`), `utils.sh` helpers, the `gen-py-events.py` test app, and many lttng CLI wrapper functions. Risks: heavy mutable global state (`TRACE_PATH`, `tracee_pids`), `mktemp -u` race potential, and broad coupling to exact CLI/output semantics.
