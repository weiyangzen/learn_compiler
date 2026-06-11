# Research: sources/lttng-tools/extras/Makefile.am

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/extras/Makefile.am`
Top-level Automake fragment for `extras`, declaring only `bindings` and `core-handler` subdirectories. Its role is purely build graph wiring behind the `extras` feature gate from `configure.ac`. Risk is minimal, but anything not listed here is invisible to recursive builds/dist.
