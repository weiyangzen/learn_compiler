# Research: sources/lttng-tools/src/lib/tpp/consumerd.hpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/tpp/consumerd.hpp`
- Purpose: tracepoint provider header for consumer daemon probes.
- Key symbols/config: `LTTNG_UST_TRACEPOINT_PROVIDER lttng_consumerd`, include-path macro, standard UST tracepoint headers.
- Dependencies/integration: paired with `consumerd.cpp`; intended for consumer daemon instrumentation.
- Risks/study notes: empty event block means no actual probe points are exported yet.
