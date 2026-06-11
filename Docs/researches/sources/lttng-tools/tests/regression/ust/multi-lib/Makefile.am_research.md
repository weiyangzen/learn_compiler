# Research: sources/lttng-tools/tests/regression/ust/multi-lib/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/multi-lib/Makefile.am`
- Purpose: complex Automake setup for multi-library/provider/callsite upgrade tests using many shared modules and two executable configurations.
- Important symbols/configuration: `exec-with-callsites` vs `exec-without-callsites` toggle `HAS_CALLSITES`; numerous `libprobes_*` libraries build the same probe source with different activation macros; `libcallsites_1/2` vary embedded payload `VALUE`.
- Dependencies/integration: depends on `popt`, `dlopen`/`dlsym` runtime loading, UST shared providers, and local `test_multi_lib`.
- Risks/study notes: this directory is about symbol/probe registration behavior under dynamic loading/unloading. The many nearly identical libraries are deliberate test inputs, not duplication by accident.
