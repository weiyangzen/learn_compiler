# Research: sources/lttng-modules/include/counter/counter-types.h

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/lttng-modules/include/counter/counter-types.h`
- Purpose: core in-memory data structures for LTTng counters.
- Key symbols/config: `lib_counter_dimension`, `lib_counter_layout`, `enum lib_counter_arithmetic`, `struct lib_counter` with dimensions, saturation limits, `global_sum_step`, embedded config, channel/percpu layouts.
- Dependencies/integration: shared type layer between API and implementation.
- Risks/study notes: both `config.arithmetic` and top-level `arithmetic` exist, so readers need to verify which field is authoritative in implementation files not shown.
