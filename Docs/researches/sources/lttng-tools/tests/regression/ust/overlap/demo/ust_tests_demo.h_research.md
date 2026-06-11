# Research: sources/lttng-tools/tests/regression/ust/overlap/demo/ust_tests_demo.h

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/overlap/demo/ust_tests_demo.h`
Purpose: declares provider `ust_tests_demo` with `starting` and `done` events, both single-`int` payload events, plus loglevel and EMF model URI annotations. This tests metadata carrying loglevel and model URI annotations, not just payload fields.
Study notes: important symbols are `TRACEPOINT_LOGLEVEL` and `TRACEPOINT_MODEL_EMF_URI` attached to both events. Risk: model URI strings and loglevel metadata are part of expected metadata shape, so “cleanup” edits here can invalidate overlap/metadata tests.
