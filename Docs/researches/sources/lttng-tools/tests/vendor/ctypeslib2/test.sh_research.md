# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test.sh

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test.sh`
Purpose: ad hoc test runner script. It sets `PYTHONPATH`, builds `test/data/test-callbacks.so` with `gcc`, then runs every `test/*.py` under both `python2` and `python3` except helper modules.

Dependencies/integration: depends on `readlink -f`, GCC, shared-library compilation flags, and both Python runtimes. Risk/study note: this reflects historical dual-version support and is not hermetic; it writes to `/tmp/ctypeslib` and assumes local toolchain availability.
