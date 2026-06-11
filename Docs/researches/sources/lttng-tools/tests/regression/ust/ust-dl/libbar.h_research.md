# Research: sources/lttng-tools/tests/regression/ust/ust-dl/libbar.h

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-dl/libbar.h`
Purpose: export header for `bar()`. It marks the symbol with `LTTNG_EXPORT`.
Study notes: tiny but ABI-relevant because the exported symbol is resolved via linked dependencies in the dlopen test. Risk is negligible.
