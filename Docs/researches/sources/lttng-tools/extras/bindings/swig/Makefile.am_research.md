# Research: sources/lttng-tools/extras/bindings/swig/Makefile.am

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/extras/bindings/swig/Makefile.am`
Conditional recursion gate: enters `python/` only when `PYTHON_BINDING` is enabled by `configure.ac`. This ties the subtree directly to the `--enable-python-bindings` option. Risk: disabled-by-default bindings can bit-rot because this directory is skipped in normal builds.
