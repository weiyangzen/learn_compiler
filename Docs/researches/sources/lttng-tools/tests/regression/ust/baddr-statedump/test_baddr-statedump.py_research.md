# Research: sources/lttng-tools/tests/regression/ust/baddr-statedump/test_baddr-statedump.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/baddr-statedump/test_baddr-statedump.py`
- Purpose: confirms that tracing the stripped/debug-linked test program produces key UST statedump events for binary info, build ID, and debug link.
- Important symbols: expected events are `lttng_ust_statedump:*`; the test starts a user session with wildcard rule `"*"`, runs `prog.strip`, then iterates the trace with `bt2`.
- Dependencies/integration: depends on the build products from the local `Makefile.am`, `lttngtest` environment management, and Babeltrace event iteration.
- Risks/study notes: it checks only presence (`count > 0`), not payload correctness. This makes it a broad smoke test for statedump coverage rather than a metadata-content verifier.
