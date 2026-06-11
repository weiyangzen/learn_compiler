# Research: sources/lttng-tools/tests/regression/ust/linking/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/linking/Makefile.am`
- Purpose: builds several linkage variants of the same tracepoint-using demo: built-in probes, static provider libraries, optional shared providers, and a no-provider dynamic executable.
- Important symbols/configuration: `demo_builtin`, `demo_static`, optional `demo`, static/shared provider libraries, and `demo_preload`; `TRACEPOINT_PROBE_DYNAMIC_LINKAGE` is enabled for the shared-provider case.
- Dependencies/integration: heavily exercises provider linkage modes, libtool shared module flags, and out-of-tree script distribution.
- Risks/study notes: this directory is explicitly ABI/linkage-oriented. The expectation that `demo` emits zero events unless preloaded is an important integration property.
