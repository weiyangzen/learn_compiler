# Research: sources/lttng-ust/extras/Makefile.am

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-ust/extras/Makefile.am`
Purpose: minimal Automake file for the `extras` subtree. It adds `$(srcdir)/abi` to `EXTRA_DIST` so ABI artifacts are recursively included in source distributions.

Integration: distribution packaging only; no build logic beyond shipping extra ABI data.
