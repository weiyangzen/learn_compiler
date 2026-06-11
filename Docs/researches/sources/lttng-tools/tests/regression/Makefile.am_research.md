# Research: sources/lttng-tools/tests/regression/Makefile.am

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/Makefile.am`
- Central manifest for the regression suite, splitting tests into parallel `TESTS` and ordered `SERIAL_TESTS`.
- Key configuration: `TEST_EXTENSIONS = .serial`, custom `SERIAL_LOG_DRIVER`, Linux-only `kernel/` subtree, and large conditional expansions under `HAVE_LIBLTTNG_UST_CTL`, Java agent flags, `IS_LINUX`, and `PYTHON_BINDING`.
- Integration role is orchestration: it wires together shell, Python, and compiled helpers across the regression surface and makes concurrency choices explicit.
- Main risk is maintenance complexity: test membership is duplicated by hand, and the gating matrix is large enough that missing a condition or path update would be easy.
