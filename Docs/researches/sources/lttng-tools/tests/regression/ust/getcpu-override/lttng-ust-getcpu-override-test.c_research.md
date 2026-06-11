# Research: sources/lttng-tools/tests/regression/ust/getcpu-override/lttng-ust-getcpu-override-test.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/getcpu-override/lttng-ust-getcpu-override-test.c`
- Purpose: provides a deterministic `getcpu` override plugin for UST.
- Important symbols: `plugin_getcpu()` returns a repeating pseudo-random CPU sequence derived from a 256-entry static table modulo `_SC_NPROCESSORS_CONF`; `lttng_ust_getcpu_plugin_init()` registers it via `lttng_ust_getcpu_override()`.
- Dependencies/integration: depends on `<lttng/ust-getcpu.h>` and exports a well-known plugin init symbol.
- Risks/study notes: comments make clear this is probabilistic validation, not proof of perfect correctness. CPU IDs vary with configured processor count, so tests must reconstruct the same modulo behavior.
