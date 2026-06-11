# Research: sources/lttng-ust/m4/ax_c___attribute__.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ax_c___attribute__.m4`
Purpose: detect compiler support for GNU `__attribute__`. It caches `ax_cv___attribute__`, compiles a tiny C fragment using `__attribute__((unused))`, and defines `HAVE___ATTRIBUTE__` on success. Integration role is enabling attribute-based source conditionals elsewhere in the project. Study note: this is feature availability only, not per-attribute granularity.
