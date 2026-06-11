# Research: sources/lttng-tools/src/common/domain.cpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/domain.cpp`
- Purpose: parsing and conversion utilities between string domain names, `lttng_domain_type`, and C++ `lttng::domain_class`.
- Important symbols: `lttng_domain_type_parse()`, `lttng_domain_type_str()`, `lttng::get_domain_class_from_lttng_domain_type()`.
- Dependencies/integration/risks: bridges CLI/config strings and internal enum model; unknown domain strings return `LTTNG_ERR_UNK`, while unsupported enum-to-`domain_class` conversion throws via `LTTNG_THROW_INVALID_ARGUMENT_ERROR`, so callers must separate recoverable parse failures from exceptional programmer errors.
