# Research: sources/lttng-tools/tests/regression/ust/type-declarations/type-declarations.c

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/type-declarations/type-declarations.c`
Purpose: tiny emitter for enum-type-declaration testing. It fires two iterations of `tptest` and `tptest_bis`, then one `test_auto`, for an expected total of five events.
Study notes: `TRACEPOINT_DEFINE` and `TRACEPOINT_CREATE_PROBES` are both set in one TU, so this binary owns the provider definitions. Risk is minimal; changes mostly affect emitted sequence/order relied on by the Python test.
