# Research: sources/lttng-tools/include/lttng/domain-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/domain-internal.hpp`
Purpose: internal parsing/stringification helpers for domain types. Important symbols: `lttng_domain_type_parse()` and `lttng_domain_type_str()`. Dependencies: public `domain.h` and error-code definitions. Integration role: likely used by CLI/config/MI code to convert between textual domain identifiers and enum values. Risks/study notes: minimal API, but domain-string mapping must stay synchronized with the public enum, including newer agent domains.
