# Research: sources/lttng-modules/include/counter/counter.h

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/lttng-modules/include/counter/counter.h`
- Purpose: public function declarations for creating, destroying, reading, aggregating, and clearing counters.
- Key symbols/config: `lttng_counter_create/destroy`, `get_nr_dimensions`, `get_max_nr_elem`, `read`, `aggregate`, `clear`.
- Dependencies/integration: user-facing kernel API built on the config/type headers and inline add API.
- Risks/study notes: read/aggregate signatures expose overflow/underflow reporting, matching bitmap state maintained by inline add logic.
